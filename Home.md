Welcome to the Seep wiki!

1. bug Julian in a friendly manner
2. think about other possible keywords or behavior and spec it out here
3. become familiar with [jsonschema](https://github.com/Julian/jsonschema), especially the validators
4. start writing unit tests

### purpose 
Allow for optional data coercion (i.e. tranformation/conversion) of properties (and their names) during the validation process.


### brainstorming

Julian's thoughts

	deserializer = SeepDeserializer(schema, coersions={"integer" : int}).deserialize(instance)


Shaun thoughts

a possible test case: a property that could be passed in many forms

	start_time = "2007-03-01T13:00:00Z"	# a string with an ISO date
	start_time = "yesterday"		# a string with some natural language
	start_time = 10				# a number representing 10 o'clock today
	start_time = -2				# a number representing 2 hours ago
	start_time = "-2m"			# s string using some magic syntax denoting 2 minutes ago

some schema

	event =  {
		"type" : "object",
		"additionalProperties" : False,
		"properties" : {
			"start_time" : { "type" : "string" },
		},
		"required" : [ 'start' ]
	}

we will want to synthesize the property into some internal form, presumably a python datetime.  The code that validates the input probably does nearly as much work as the code required to convert the input to an internal representation.  

The question is, if we know we're going to be coercing the data into the new form, should we bother running through an initial 'validation' step first, or is it better to do so in one pass (e.g. a coersion function attempts to convert the data to the new representation and if it fails, also fails validation)


	def mydatetime_coersion_function(input):
		if success:
			return new_representation_of_input
		raise ValidationError
	
	# some possibilities:
	"scheduled_start" : {"type" : mydatetime_coersion_function }
	"scheduled_start" : {"type" : "mydatetime" }  # "mydatetime" and mydatetime_coersion_function is registered with the validator








### other randomness

a simple wrapper I found useful

	progress = {
		"type" : "string",
		"enum" : [ "UNASSIGNED", "NOT_ACCEPTED", "NOT_STARTED", "IN_PROGRESS", "COMPLETED", "OBSOLETE" ]
	}

	task = {
		"type" : "object",
		"additionalProperties" : False,
		"properties" : {
			"name" : { "type" : "string" },
			"number" : { "type" : "number" }
		},
		"required" : [ 'name' ]
	}

	assigned_task =  Schema(task).add({
		"scheduled_start" : {"type" : "string", "coerce" : "mydatetime" },
		"scheduled_duration" : {"type" : "number"},
	})

	active_task = Schema(assigned_task).add({
		"actual_start" : {"type" : "string"},
		"actual_duration" : {"type" : "number"},
		"progress" : progress,
	})


	active_task(data)   # use __callable__ 
	active_task.validate(data)  

