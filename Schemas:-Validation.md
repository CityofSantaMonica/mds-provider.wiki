 The [`mds.schema.validation`](https://github.com/CityofSantaMonica/mds-provider/blob/master/mds/schema/validation.py) module supports validating MDS Provider data against the published [MDS JSON Schema](https://github.com/CityOfLosAngeles/mobility-data-specification/tree/master/generate_schema) documents.

This module exports the `ProviderDataValidator` class, which works hand-in-hand with the [[ProviderSchema|Schemas: Introspection]] class.

## Example Usage

The easiest way is to create an instance of a validator for a schema type and (git) reference, and then run validation against some input data:

```python
from mds.schema.validation import ProviderDataValidator

validator = ProviderDataValidator(schema_type="status_changes", ref="dev")
data = {}

for error in validator.validate(data):
    print(error)
```

Outputs:

```console
'version' is a required property
'data' is a required property
```

With more complete/complex data and errors:

```python
data = { "version": "0.2.0", "data": { "status_changes": [{}] } }

for error in validator.validate(data):
    print(error)
```

Outputs:

```console
'provider_name' is a required property
'provider_id' is a required property
'device_id' is a required property
'vehicle_id' is a required property
'vehicle_type' is a required property
'propulsion_type' is a required property
'event_type' is a required property
'event_type_reason' is a required property
'event_time' is a required property
'event_location' is a required property
{} is valid under each of {'properties': {'event_type': {'type': 'string', 'description': 'The type of the event', 'enum': ['reserved']}, 'event_type_reason': {'type': 'string', 'description': 'The reason for the event', 'enum': ['user_pick_up']}}}, {'properties': {'event_type': {'type': 'string', 'description': 'The type of the event', 'enum': ['unavailable']}, 'event_type_reason': {'type': 'string', 'description': 'The reason for the event', 'enum': ['default', 'low_battery', 'maintenance']}}}, {'properties': {'event_type': {'type': 'string', 'description': 'The type of the event', 'enum': ['removed']}, 'event_type_reason': {'type': 'string', 'description': 'The reason for the event', 'enum': ['service_end', 'rebalance_pick_up', 'maintenance_pick_up']}}}, {'properties': {'event_type': {'type': 'string', 'description': 'The type of the event', 'enum': ['available']}, 'event_type_reason': {'type': 'string', 'description': 'The reason for the event', 'enum': ['service_start', 'user_drop_off', 'rebalance_drop_off', 'maintenance_drop_off']}}}
```

If you already have an instance of `ProviderSchema`, this can be used to initialize a validator:

```python
from mds.schema import ProviderSchema
from mds.schema.validation import ProviderDataValidator

schema = ProviderSchema(schema_type="status_changes", ref="dev")
validator = ProviderDataValidator(provider_schema=schema)
data = {}

for error in validator.validate(data):
    print(error)
```

A shortcut for the above is to simply call `validate()` on the `ProviderSchema` instance itself:

```python
from mds.schema import ProviderSchema
from mds.schema.validation import ProviderDataValidator

schema = ProviderSchema(schema_type="status_changes", ref="dev")
data = {}

for error in schema.validate(data):
    print(error)
```