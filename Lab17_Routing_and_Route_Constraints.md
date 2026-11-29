# Lab 17 -- Routing & Route Constraints

**Course:** 2401CS521 -- Building RESTful APIs with ASP.NET Core\
**University:** Darshan University\
**Lab:** 17\
**Topic:** Routing & Route Constraints

> Based on the official 2401CS521 Lab Manual.

## 1. Lab Questions

### Part A

1.  Add route parameters to `GetById()`, `UpdateById()` and
    `DeleteById()` of all controllers and apply `:int` and `:min(1)`
    constraints.
2.  Add `GET /api/courses/code/{code}` using a regex constraint for the
    course-code pattern, for example `2401CS521`.

### Part B

3.  Add a nested route `GET /api/courses/{courseId}/assignments` to
    return the assignments of one course.
4.  Apply a constraint such as `:alpha`, `:length(n)` or `:bool` on one
    more route.

## 2. Routing

Routing decides which controller action handles an incoming HTTP
request.

Example:

``` csharp
[HttpGet("{id}")]
public IActionResult GetById(int id)
{
    // ...
}
```

For `/api/Roles/5`, the value `5` is passed as `id`.

## 3. Route Parameters

A route parameter is a value placed inside the URL.

``` csharp
[HttpGet("{id}")]
```

Here `{id}` is the route parameter.

With model binding:

``` csharp
[FromRoute] int id
```

the value is read from the route.

## 4. Route Constraints

A route constraint restricts the type or format of a route parameter.

General syntax:

``` text
{parameter:constraint}
```

### `:int`

``` csharp
[HttpGet("{id:int}")]
```

The value must be an integer.

### `:min(1)`

``` csharp
[HttpGet("{id:int:min(1)}")]
```

The value must be an integer and must be at least `1`.

Valid:

``` text
/api/Roles/1
/api/Roles/10
```

Invalid:

``` text
/api/Roles/0
/api/Roles/-1
/api/Roles/abc
```

## 5. Question 1 -- Apply `:int:min(1)`

For `GetById()`, `UpdateById()` and `DeleteById()` use:

``` csharp
[HttpGet("{id:int:min(1)}")]
```

``` csharp
[HttpPut("{id:int:min(1)}")]
```

``` csharp
[HttpDelete("{id:int:min(1)}")]
```

This has been applied to the relevant controllers:

-   `UsersController`
-   `RolesController`
-   `CoursesController`
-   `AssignmentsController`
-   `SubmissionsController`

Example:

``` csharp
[HttpGet("{id:int:min(1)}")]
public async Task<IActionResult> GetById(
    [FromRoute] int id)
{
    // ...
}
```

## 6. Question 2 -- Regex Course Code

Required route:

``` text
GET /api/courses/code/{code}
```

Example course code:

``` text
2401CS521
```

The pattern is:

``` text
4 digits + 2 letters + 3 digits
```

Regex:

``` text
^\d{4}[A-Za-z]{2}\d{3}$
```

Meaning:

  Pattern         Meaning
  --------------- -------------------
  `^`             Start
  `\d{4}`         Exactly 4 digits
  `[A-Za-z]{2}`   Exactly 2 letters
  `\d{3}`         Exactly 3 digits
  `$`             End

### CoursesController

``` csharp
[HttpGet("code/{code:regex(^\d{4}[A-Za-z]{2}\d{3}$)}")]
public async Task<IActionResult> GetByCode(
    [FromRoute] string code)
{
    var course = await _context.Courses
        .Include(c => c.Faculty)
        .FirstOrDefaultAsync(c =>
            c.CourseCode == code);

    if (course == null)
    {
        var response = new ApiResponse<CourseResponseDto>
        {
            Status = 404,
            Message = "Course not found.",
            Success = false,
            Data = null
        };

        return NotFound(response);
    }

    var data = _mapper.Map<CourseResponseDto>(course);

    var successResponse = new ApiResponse<CourseResponseDto>
    {
        Status = 200,
        Message = "Course retrieved successfully.",
        Success = true,
        Data = data
    };

    return Ok(successResponse);
}
```

Test:

``` text
GET /api/Courses/code/2401CS521
```

A code such as `2401C521` does not match because it has only one letter.

## 7. Question 3 -- Nested Route

Required:

``` text
GET /api/courses/{courseId}/assignments
```

Example:

``` text
GET /api/Courses/1/assignments
```

This means:

> Return all assignments belonging to Course 1.

The nested route belongs to **`CoursesController` only**. It does not
need to be added to every controller.

### CoursesController

``` csharp
[HttpGet("{courseId:int:min(1)}/assignments")]
public async Task<IActionResult> GetAssignmentsByCourse(
    [FromRoute] int courseId)
{
    var course = await _context.Courses
        .FirstOrDefaultAsync(c =>
            c.CourseId == courseId);

    if (course == null)
    {
        var response = new ApiResponse<object>
        {
            Status = 404,
            Message = "Course not found.",
            Success = false,
            Data = null
        };

        return NotFound(response);
    }

    var assignments = await _context.Assignments
        .Include(a => a.Course)
        .Include(a => a.CreatedByUser)
        .Where(a => a.CourseId == courseId)
        .ToListAsync();

    var data =
        _mapper.Map<List<AssignmentResponseDto>>(assignments);

    var successResponse =
        new ApiResponse<List<AssignmentResponseDto>>
        {
            Status = 200,
            Message = "Assignments of the course retrieved successfully.",
            Success = true,
            Data = data
        };

    return Ok(successResponse);
}
```

Important line:

``` csharp
.Where(a => a.CourseId == courseId)
```

It returns only assignments for the selected course.

## 8. Question 4 -- Additional Constraint

We use `:alpha` in `AssignmentsController`.

``` csharp
[HttpGet("status/{status:alpha}")]
```

Example:

``` text
GET /api/Assignments/status/Upcoming
```

The `:alpha` constraint requires alphabetic characters.

The action can then perform business validation:

``` csharp
if (status != "Upcoming" && status != "Overdue")
{
    // Bad request
}
```

So:

-   `:alpha` → checks the route format.
-   `if` validation → checks allowed business values.

## 9. Important Routes

### Roles

``` text
GET /api/Roles/1
PUT /api/Roles/1
DELETE /api/Roles/1
```

### Users

``` text
GET /api/Users/1
PUT /api/Users/1
DELETE /api/Users/1
```

### Courses

``` text
GET /api/Courses/1
PUT /api/Courses/1
DELETE /api/Courses/1
```

### Course by Code

``` text
GET /api/Courses/code/2401CS521
```

### Nested Assignments

``` text
GET /api/Courses/1/assignments
```

### Assignment Status

``` text
GET /api/Assignments/status/Upcoming
```

### Submissions

``` text
GET /api/Submissions/1
PUT /api/Submissions/1
DELETE /api/Submissions/1
```

## 10. Final Checklist

-   [x] `:int` constraint
-   [x] `:min(1)` constraint
-   [x] Constraints on ID routes of all relevant controllers
-   [x] Regex constraint for course code
-   [x] Nested course → assignments route
-   [x] Additional `:alpha` constraint
-   [x] `[FromRoute]` model binding

## 11. Viva Questions

### What is routing?

Routing maps an incoming URL to a controller action.

### What is a route parameter?

A value passed through the URL, such as `1` in `/api/Roles/1`.

### What does `:int` do?

It ensures that the route parameter is an integer.

### What does `:min(1)` do?

It ensures that the numeric route parameter is at least `1`.

### What is a nested route?

A route representing a child resource under a parent resource.

Example:

``` text
/api/Courses/1/assignments
```

### What is a regex constraint?

It checks whether a route parameter follows a specified
regular-expression pattern.

### What does `:alpha` do?

It restricts a route parameter to alphabetic characters.

### What is `[FromRoute]`?

It gets a parameter value from the URL route.

### Is Question 3 required in every controller?

No. The nested course/assignment route belongs to `CoursesController`.

### Is Question 4 required in every controller?

No. The manual asks for the constraint on one more route, so one
suitable route is enough.
