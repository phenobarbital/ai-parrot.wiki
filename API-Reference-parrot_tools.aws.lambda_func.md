# parrot_tools.aws.lambda_func

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/lambda_func.py)

AWS Lambda Toolkit for AI-Parrot.

Provides management and invocation of AWS Lambda functions.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `CreateFunctionInput`

Input for creating a new Lambda function.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  | The name of the Lambda function. |
| `runtime` | `str` |  | The identifier of the function's runtime (e.g., 'python3.9'). |
| `role` | `str` |  | The Amazon Resource Name (ARN) of the function's execution role. |
| `handler` | `str` |  | The name of the method within your code that Lambda calls to execute your function. |
| `description` | `Optional[str]` |  | A description of the function. |
| `timeout` | `int` |  | The amount of time (in seconds) that Lambda allows a function to run before stopping it. |
| `memory_size` | `int` |  | The amount of memory available to the function at runtime. |
| `publish` | `bool` |  | Set to true to publish the first version of the function during creation. |
| `zip_file` | `Optional[str]` |  | The base64-encoded contents of the .zip file containing your deployment package. |
| `s3_bucket` | `Optional[str]` |  | An Amazon S3 bucket in the same AWS Region as your function. |
| `s3_key` | `Optional[str]` |  | The Amazon S3 key of the deployment package. |
| `s3_object_version` | `Optional[str]` |  | For versioned S3 objects, the version of the deployment package object to use. |
| `environment` | `Optional[Dict[str, str]]` |  | Environment variables for the function. |

## Class `DeleteFunctionInput`

Input for deleting a Lambda function.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  | The name of the Lambda function, version, or alias. |
| `qualifier` | `Optional[str]` |  | Specify a version number to delete a specific version. |

## Class `GetFunctionInput`

Input for getting Lambda function details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  | Name of the Lambda function, version, or alias. |
| `qualifier` | `Optional[str]` |  | Version or alias to get details for. |

## Class `InvokeFunctionInput`

Input for invoking a Lambda function.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  | Name of the Lambda function, version, or alias. |
| `payload` | `Optional[str]` |  | JSON payload to send to the function (string format). |
| `invocation_type` | `str` |  | Invocation type: 'RequestResponse' (synchronous), 'Event' (asynchronous), or 'DryRun'. |
| `log_type` | `str` |  | Set to 'Tail' to include the execution log in the response. |
| `qualifier` | `Optional[str]` |  | Version or alias to invoke. |

## Class `LambdaToolkit`

Toolkit for managing and invoking AWS Lambda functions.

Each public method is exposed as a separate tool with the `aws_lambda_` prefix.

Available Operations:
- aws_lambda_list_functions: List Lambda functions
- aws_lambda_get_function: Get function details
- aws_lambda_invoke: Invoke a function
- aws_lambda_create_function: Create a new function (deploy code)
- aws_lambda_update_function_code: Update function code
- aws_lambda_delete_function: Delete a function

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `LambdaToolkit.aws_lambda_list_functions`

List Lambda functions with pagination.

`aws_lambda_list_functions(limit: int = 50, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `LambdaToolkit.aws_lambda_get_function`

Get detailed information about a Lambda function.

`aws_lambda_get_function(function_name: str, qualifier: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  |  |
| `qualifier` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `LambdaToolkit.aws_lambda_invoke`

Invoke a Lambda function.

`aws_lambda_invoke(function_name: str, payload: Optional[str] = None, invocation_type: str = 'RequestResponse', log_type: str = 'None', qualifier: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  |  |
| `payload` | `Optional[str]` | `None` |  |
| `invocation_type` | `str` | `'RequestResponse'` |  |
| `log_type` | `str` | `'None'` |  |
| `qualifier` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `LambdaToolkit.aws_lambda_create_function`

Create a new Lambda function.

You must provide code via `zip_file` (base64 encoded string) OR
`s3_bucket` and `s3_key`.

`aws_lambda_create_function(function_name: str, runtime: str, role: str, handler: str, description: Optional[str] = None, timeout: int = 3, memory_size: int = 128, publish: bool = False, zip_file: Optional[str] = None, s3_bucket: Optional[str] = None, s3_key: Optional[str] = None, s3_object_version: Optional[str] = None, environment: Optional[Dict[str, str]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  |  |
| `runtime` | `str` |  |  |
| `role` | `str` |  |  |
| `handler` | `str` |  |  |
| `description` | `Optional[str]` | `None` |  |
| `timeout` | `int` | `3` |  |
| `memory_size` | `int` | `128` |  |
| `publish` | `bool` | `False` |  |
| `zip_file` | `Optional[str]` | `None` |  |
| `s3_bucket` | `Optional[str]` | `None` |  |
| `s3_key` | `Optional[str]` | `None` |  |
| `s3_object_version` | `Optional[str]` | `None` |  |
| `environment` | `Optional[Dict[str, str]]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `LambdaToolkit.aws_lambda_update_function_code`

Update the code of an existing Lambda function.

You must provide code via `zip_file` (base64 encoded string) OR
`s3_bucket` and `s3_key`.

`aws_lambda_update_function_code(function_name: str, zip_file: Optional[str] = None, s3_bucket: Optional[str] = None, s3_key: Optional[str] = None, s3_object_version: Optional[str] = None, publish: bool = False) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  |  |
| `zip_file` | `Optional[str]` | `None` |  |
| `s3_bucket` | `Optional[str]` | `None` |  |
| `s3_key` | `Optional[str]` | `None` |  |
| `s3_object_version` | `Optional[str]` | `None` |  |
| `publish` | `bool` | `False` |  |

Returns: `Dict[str, Any]`

### Method `LambdaToolkit.aws_lambda_delete_function`

Delete a Lambda function.

`aws_lambda_delete_function(function_name: str, qualifier: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  |  |
| `qualifier` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

## Class `ListFunctionsInput`

Input for listing Lambda functions.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of functions to return per call |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `UpdateFunctionCodeInput`

Input for updating the code of a Lambda function.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `function_name` | `str` |  | The name of the Lambda function. |
| `zip_file` | `Optional[str]` |  | The base64-encoded contents of the .zip file containing your deployment package. |
| `s3_bucket` | `Optional[str]` |  | An Amazon S3 bucket in the same AWS Region as your function. |
| `s3_key` | `Optional[str]` |  | The Amazon S3 key of the deployment package. |
| `s3_object_version` | `Optional[str]` |  | For versioned S3 objects, the version of the deployment package object to use. |
| `publish` | `bool` |  | Set to true to publish a new version of the function after updating the code. |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
