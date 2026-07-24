
# Problem Details Exception

*This model accepts additional fields of type Object.*

## Structure

`ProblemDetailsException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | - |
| `title` | `String` | Optional | - |
| `status` | `Integer` | Optional | - |
| `detail` | `String` | Optional | - |
| `instance` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue ProblemDetailsException => e
  puts "Caught ProblemDetailsException: #{e.message}"
end
```

