DISCLAIMER: this feature is not officially included in the jsonschema. Therefore, caution must be taken as this is not an official extension.

One of the ideas to extend the applications of the seep is to allow magic UDFs to be passed in the schema's syntax:
Take the following example:
```json
{
  "$id": "https://example.com/person.schema.json",
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Person",
  "type": "object",
  "properties": {
    "id": {
      "type": "string",
      "description": "The person's generated id.",
      "default": 
    },
    "name": {
      "type": "string",
      "description": "The person's name."
    },
    "registration_date": {
      "description": "The registration date of the person.",
      "type": "date-time",
      "default": "!NOW()"
    }
  }
}
```
It's not hard to define a customized language to allow default computations. In this case, `!NOW()` is purposed to date a json that is passed to the schema validator. Other examples could be defining `!UUID()` to generate uuid4, `!DAYS_LATER(N)` to date an expiry date or something, etc. Let's call this _magic syntax_ for the purpose of this wiki.

Inspired by Seep, we can implement this by defining a custom "properties validator" of the jsonschema module whose actual job is not to perform any validation, but rather to set the default values if missing in a passed json. This validator extends the work of actual validators of draft classes. Therefore, passed json are validated using the schema drafts as well as setting their defaults.

Having the description above in mind, one can see how the following snippet can achieve the default setting task along with the rest of the validations:
```python
import jsonschema.validators
from datetime import datetime, timedelta, timezone
import uuid

def _set_defaults(validator, properties, instance, schema):
        """
        function to be passed as a properties validator to set default values
        according to magic syntax:
        In general, the default value could populate missing values of an
        instance. In case the default value is specified as:
            1- !UUID(): the default instance becomes a random uuid4
            2- !NOW(): the default instance becomes now time
            3- !DAYS_LATER(N): the default instance becomes a datetime
                pointing to N days later.
        """
        # set the defaults
        for property, subschema in properties.items():
            value = instance.get(property)
            default_instance = subschema.get("default")
            if default_instance is not None and value is None and all(
                each_dependency in instance for each_dependency in
                schema.get("dependencies", {}).get(property, [])
                ):
                # magic commands to pass non-constant values
                if isinstance(default_instance, str) and \
                        default_instance.startswith("!"):
                    # pass new uuid
                    if default_instance == "!UUID()":
                        default_instance = str(uuid.uuid4())
                    # pass now time
                    elif default_instance == "!NOW()":
                        default_instance = datetime.now(tz=timezone.utc).isoformat(timespec='seconds')
                    # pass n days later than now
                    elif default_instance.startswith("!DAYS_LATER("):
                        n_days = default_instance.split('(')[1].split(')')[0]
                        n_days = int(n_days)
                        n_days_later_datetime = \
                            datetime.now(tz=timezone.utc).date() + timedelta(days=n_days)
                        default_instance = n_days_later_datetime.isoformat()

                # set default on the property's value
                instance[property] = default_instance

# defining the magic default setter to populate missing values in a json
# Note that, this validator does not validate anything. It only uses the
# same infrastructure of jsonschema.validators to set default values
_MagicDefaultSetter = jsonschema.validators.create(
    meta_schema={}, validators={"properties": _set_defaults},
    version='MagicDefaultSetter',
)

def get_magic_validator(schema):
    """
    function to create a json schema validator that can set default
    values of the properties in the passed json instance
    """
    # extracts the schema validator, and defaults to the latest validator
    validator_class = jsonschema.validators.validator_for(schema)

    def properties_with_defaults(validator, properties, instance, schema):
        # if there are any errors from the original validator_class yield it
        # we intentionally check this before setting the default, to verify
        # the passed json is strictly valid
        for error in validator_class.VALIDATORS["properties"](
            validator, properties, instance, schema
        ):
            yield error

        subschemas = [(instance, schema)]
        while subschemas:
            subinstance, subschema = subschemas.pop()
            _MagicDefaultSetter(subschema).validate(subinstance)
            subschemas.extend(
                (subinstance[property], subsubschema) # another alternative (subinstance.setdefault(property, "!undefined"), subsubschema)
                for property, subsubschema in
                subschema.get("properties", {}).items()
                if property in subinstance
            )

    # define an IValidator class that is able to set defaults
    MagicValidator = jsonschema.validators.extend(
            validator_class,
            validators={"properties" : properties_with_defaults},
            version='MagicValidator',
        )
    return MagicValidator(schema)
```

Store the snippet above in a file called `default_setter_validator.py`. To demonstrate that this magic syntax works:
```python
from unittest.mock import Mock, patch
from unittest import TestCase
from datetime import datetime, timezone
import jsonschema
from default_setter_validator import get_magic_validator

class TestMagicValidator(TestCase):
    """
    tests copy-right of Julian/Seep to check the default setter functionalities
    also testing magic syntax of the validator
    """
    
    def setUp(self):
        pass

    def test_it_sets_defaults(self):
        data = {}
        schema = {"properties": {"foo": {"default": 12}}}
        validator = get_magic_validator(schema)
        validator.validate(data)
        self.assertEqual(data, {"foo": 12})

    def test_it_sets_nested_defaults(self):
        data = {}
        schema = {
            "properties": {
                "baz": {"default": 123},
                "foo": {
                    "default": {},
                    "properties": {"bar": {"default": []}},
                },
            },
        }
        validator = get_magic_validator(schema)
        validator.validate(data)
        self.assertEqual(data, {"baz": 123, "foo": {"bar": []}})

    def test_identity_instantiate(self):
        data = {"foo": 12}
        schema = {"properties": {"foo": {}}}
        validator = get_magic_validator(schema)
        validator.validate(data)
        self.assertEqual(data, {"foo": 12})

    def test_validation_errors_are_still_errors(self):
        with self.assertRaises(jsonschema.ValidationError):
            validator = get_magic_validator({"type": "integer"})
            validator.validate("foo")

    def test_magic_syntax(self):
        data = {}
        schema = {
            "properties": {
                "foo": {"default": "!UUID()"},
                "bar": {"default": "!NOW()"},
                "baz": {"default": "!DAYS_LATER(5)"}
            },
        }
        validator = get_magic_validator(schema)
        with patch("default_setter_validator.uuid.uuid4") as mock_utils, \
            patch("default_setter_validator.datetime") as mock_dt:
            mock_dt.now = Mock(return_value=datetime(2020, 1, 1, 0, 0, 0, tzinfo=timezone.utc))
            mock_utils.return_value = "16fd2706-8baf-433b-82eb-8c7fada847da"
            validator.validate(data)
        expected_data = {
            "foo": "16fd2706-8baf-433b-82eb-8c7fada847da",
            "bar": "2020-01-01T00:00:00+00:00",
            "baz": "2020-01-06"
            }
        self.assertEqual(data, expected_data)
```