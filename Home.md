Welcome to the Seep wiki!

1. bug Julian in a friendly manner
2. think about other possible keywords or behavior and spec it out here
3. become familiar with [jsonschema](https://github.com/Julian/jsonschema), especially the validators
4. start writing unit tests

== purpose ==
Allow for optional data coercion (i.e. tranformation/conversion) of properties (and their names) during the validation process.

== thoughts on API ==

deserializer = SeepDeserializer(schema, coersions={"integer" : int}).deserialize(instance)