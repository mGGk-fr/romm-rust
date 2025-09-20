# \TasksApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_task_by_id_api_tasks_task_id_get**](TasksApi.md#get_task_by_id_api_tasks_task_id_get) | **GET** /api/tasks/{task_id} | Get Task By Id
[**list_tasks_api_tasks_get**](TasksApi.md#list_tasks_api_tasks_get) | **GET** /api/tasks | List Tasks
[**run_all_tasks_api_tasks_run_post**](TasksApi.md#run_all_tasks_api_tasks_run_post) | **POST** /api/tasks/run | Run All Tasks
[**run_single_task_api_tasks_run_task_name_post**](TasksApi.md#run_single_task_api_tasks_run_task_name_post) | **POST** /api/tasks/run/{task_name} | Run Single Task



## get_task_by_id_api_tasks_task_id_get

> models::TaskStatusResponse get_task_by_id_api_tasks_task_id_get(task_id)
Get Task By Id

Get the status of a task by its job ID.  Args:     request (Request): FastAPI Request object     task_id (str): Job ID of the task to retrieve status for Returns:     TaskStatusResponse: Task status information

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**task_id** | **String** |  | [required] |

### Return type

[**models::TaskStatusResponse**](TaskStatusResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_tasks_api_tasks_get

> std::collections::HashMap<String, Vec<models::TaskInfo>> list_tasks_api_tasks_get()
List Tasks

List all available tasks grouped by task type.  Args:     request (Request): FastAPI Request object Returns:     GroupedTasksDict: Dictionary with tasks grouped by their type (scheduled, manual, watcher)

### Parameters

This endpoint does not need any parameter.

### Return type

[**std::collections::HashMap<String, Vec<models::TaskInfo>>**](Vec.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## run_all_tasks_api_tasks_run_post

> Vec<models::TaskExecutionResponse> run_all_tasks_api_tasks_run_post()
Run All Tasks

Run all runnable tasks endpoint  Args:     request (Request): FastAPI Request object Returns:     TaskExecutionResponse: Task execution response with details

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<models::TaskExecutionResponse>**](TaskExecutionResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## run_single_task_api_tasks_run_task_name_post

> models::TaskExecutionResponse run_single_task_api_tasks_run_task_name_post(task_name)
Run Single Task

Run a single task endpoint.  Args:     request (Request): FastAPI Request object     task_name (str): Name of the task to run Returns:     TaskExecutionResponse: Task execution response with details

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**task_name** | **String** |  | [required] |

### Return type

[**models::TaskExecutionResponse**](TaskExecutionResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer), [HTTPBasic](../README.md#HTTPBasic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

