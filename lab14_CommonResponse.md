# Lab 14 – Common Response Wrappers

## Objective

To design a **common response wrapper** for ASP.NET Core Web API responses containing:

- Status
- Message
- Success flag
- Response payload

This provides a consistent structure for all API responses.

---

## 1. Create Common Response Wrapper

Create a `Helper` folder and add `ApiResponse.cs`.

### ApiResponse.cs

```csharp
namespace lab6.Helper;

public class ApiResponse<T>
{
    public int Status { get; set; }

    public string Message { get; set; } = string.Empty;

    public bool Success { get; set; }

    public T? Data { get; set; }
}
```

### Properties

| Property | Purpose |
|---|---|
| `Status` | HTTP status code such as 200, 201, 404 |
| `Message` | Description of the API result |
| `Success` | Indicates whether the operation was successful |
| `Data` | Actual response payload |

The `T` makes the response wrapper **generic**, so it can contain different types of data.

---

## 2. Successful Response Example

For example, when getting users:

```csharp
var response = new ApiResponse<List<User>>
{
    Status = 200,
    Message = "Users retrieved successfully.",
    Success = true,
    Data = users
};

return Ok(response);
```

The response structure will be:

```json
{
  "status": 200,
  "message": "Users retrieved successfully.",
  "success": true,
  "data": [
    {
      "userId": 1,
      "fullName": "John",
      "email": "john@example.com"
    }
  ]
}
```

---

## 3. Error Response Example

If a user is not found:

```csharp
var response = new ApiResponse<User>
{
    Status = 404,
    Message = "User not found.",
    Success = false,
    Data = null
};

return NotFound(response);
```

Response:

```json
{
  "status": 404,
  "message": "User not found.",
  "success": false,
  "data": null
}
```

---

## 6. Controller Example

Example using `UsersController`:

```csharp
[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var user = await _context.Users.FindAsync(id);

    if (user == null)
    {
        var response = new ApiResponse<User>
        {
            Status = 404,
            Message = "User not found.",
            Success = false,
            Data = null
        };

        return NotFound(response);
    }

    var successResponse = new ApiResponse<User>
    {
        Status = 200,
        Message = "User retrieved successfully.",
        Success = true,
        Data = user
    };

    return Ok(successResponse);
}
```

---
