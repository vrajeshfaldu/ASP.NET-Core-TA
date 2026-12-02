# Lab 10 — CRUD Using EF Core — II

## Overview

In this lab, we add **advanced functionality** to the CourseHub application using Entity Framework Core.

The main concepts covered are:

1. Soft Delete, Active / Inactive Users
2. User Registration and Login/Logout options
3. Assignment Evaluation, Manage Submissions
4. Automatically Creating Pending Submissions once assignment is created
9. Modifying database schema for Status

---
# Lab 10 – EF Core Methods Quick Revision

## 1. Methods Used in Lab 10

| Method | Simple Explanation 
|---|---
| `FindAsync(id)` | Finds a record using Primary Key. 
| `FirstOrDefaultAsync()` | Finds the first matching record or returns null. 
| `Where()` | Filters records based on conditions. 
| `ToListAsync()` | Gets all matching records as a list.
| `Add()` | Adds a new record to the database context. 
| `SaveChangesAsync()` | Saves changes to the database. 
| `Contains()` | Checks whether a value exists in a collection.
| `Clear()` | Clears all session data. 


**Note:** `Contains()` and `Clear()` are C# methods, not EF Core database methods.
# Part A — Advanced User Functionality

## 1.1 — Soft Delete

### What is Soft Delete?

**Soft Delete** means that we do not physically remove a record from the database.

Instead, we change a column such as `IsDeleted` to `true`.

### Example

Before deletion:

| UserId | FullName | IsDeleted |
|---|---|---|
| 1 | Rahul | false |

After soft delete:

| UserId | FullName | IsDeleted |
|---|---|---|
| 1 | Rahul | true |

The record still exists in the database.

### Why use Soft Delete?

- Preserves historical records.
- Prevents permanent data loss.
- Maintains relationships with other records.
- Allows the application to identify deleted records.

### Controller Code

```csharp
// Soft deletes a user by setting IsDeleted to true
[HttpDelete("soft/{id}")]
public async Task<IActionResult> SoftDelete(int id)
{
    var user = await _context.Users.FindAsync(id);

    if (user == null)
        return NotFound();

    user.IsDeleted = true;

    await _context.SaveChangesAsync();

    return Ok(user);
}
```
### Important Point

We are **not** doing:

```csharp
_context.Users.Remove(user);
```

because that would permanently delete the record.

---

# 1.2 — Active / Inactive User

## What is `IsActive`?

`IsActive` tells us whether a user is currently allowed to use the application.

| IsActive | Meaning |
|---|---|
| `true` | User is active |
| `false` | User is inactive |

### Example

```csharp
user.IsActive = false;

await _context.SaveChangesAsync();
```

This makes the user inactive.

### Controller Code

```csharp
// Changes the user's active or inactive status
[HttpPut("active/{id}")]
public async Task<IActionResult> ChangeActiveStatus( int id, bool isActive)
{
    var user = await _context.Users.FindAsync(id);

    if (user == null)
        return NotFound();

    user.IsActive = isActive;

    await _context.SaveChangesAsync();

    return Ok(user);
}
```


---

# 1.3 — User Registration

## What is User Registration?

Registration means creating a new user account.

The user provides information such as:

- Full Name
- Email
- Password

The information is then stored in the `Users` table.

## Controller Code

```csharp
// Registers a new user and checks whether the email already exists
[HttpPost("register")]
public async Task<IActionResult> Register(User user)
{
    var existingUser = await _context.Users
        .FirstOrDefaultAsync(u => u.Email == user.Email);

    if (existingUser != null)
        return Conflict("Email already exists.");

    user.IsActive = true;
    user.IsDeleted = false;

    _context.Users.Add(user);

    await _context.SaveChangesAsync();

    return StatusCode(201, user);
}
```



# 1.4 — Login

## What is Login?

The user provides:

- Email
- Password

The application checks:

1. Does the user exist?
2. Is the user deleted?
3. Is the user active?
4. Is the password correct?

## Controller Code

```csharp
// Checks the user's email and password and performs login
[HttpPost("login")]
public async Task<IActionResult> Login(string email, string password)
{
    var user = await _context.Users
        .FirstOrDefaultAsync(u =>
            u.Email == email &&
            u.PasswordHash == password &&
            u.IsDeleted == false);

    if (user == null)
        return Unauthorized("Invalid email or password.");

    if (!user.IsActive)
        return Unauthorized("User is inactive.");

    return Ok(user);
}
```

Inactive users cannot log in.

---

# 1.5 — Logout

## What is Logout?

Logout means ending the user's authenticated session.


## Controller Code

```csharp
// Performs logout and returns a logout success message
[HttpPost("logout")]
public IActionResult Logout()
{
    //Server-side session data is cleared
    HttpContext.Session.Clear();
    return Ok("Logout successful.");
}
```


# 1.6 — Assignment Evaluation

## What is Assignment Evaluation?

After a student submits an assignment, faculty can evaluate the submission.

Faculty can provide:

- Marks
- Remarks
- Status
- Evaluation date

For example:

Before evaluation, the evaluation fields are empty. After faculty evaluates the submission, those fields are filled in.

| Field | Before Evaluation | After Evaluation |
|---|---|---|
| SubmissionId | 10 | 10 |
| MarksObtained | — | 85 |
| Remarks | — | Good work |
| Status | pending | Graded |
| GradedAt | — | Current UTC time |


## Controller Code

Add this method to `SubmissionsController`.

```csharp
// Evaluates a student's assignment submission
[HttpPut("evaluate/{id}")]
public async Task<IActionResult> Evaluate(int id, int marks, string remarks)
{
    var submission = await _context.Submissions.FindAsync(id);

    if (submission == null)
        return NotFound();

    submission.MarksObtained = marks;
    submission.Remarks = remarks;
    submission.Status = "Graded";
    submission.GradedAt = DateTime.UtcNow;

    await _context.SaveChangesAsync();

    return Ok(submission);
}
```

## Understanding

Suppose:

```text
SubmissionId = 10
```

Faculty gives:

```text
Marks = 85
Remarks = "Good work"
```

The database becomes:

```text
MarksObtained = 85
Remarks = "Good work"
Status = "Graded"
GradedAt = current UTC time
```

### Why use `DateTime.UtcNow`?

It stores the current time in **UTC**, which is generally preferred for storing timestamps in databases.

---

# 1.7 — Submission Status

## What is Submission Status?

`Status` tells us the current state of a student's submission.

For this lab, there are four valid statuses:

| Status | Meaning |
|---|---|
| `Pending` | Student has not submitted yet |
| `Submitted` | Student has submitted |
| `Graded` | Faculty has evaluated |
| `Late` | Student submitted late |

```csharp
// Changes the status of a student's assignment submission
[HttpPut("status/{id}")]
public async Task<IActionResult> ChangeStatus(int id, string status)
{
    var validStatuses = new[]
    {
        "Pending",
        "Submitted",
        "Graded",
        "Late"
    };

    if (!validStatuses.Contains(status))
        return BadRequest("Invalid submission status.");

    var submission = await _context.Submissions.FindAsync(id);

    if (submission == null)
        return NotFound();

    submission.Status = status;

    await _context.SaveChangesAsync();

    return Ok(submission);
}
```

# 4. Important Database Changes

Before implementing Lab 10, we need to make changes to our existing database configuration.

In Lab 7, we created the following check constraint:

```csharp
entity.HasCheckConstraint(
    "CK_Submissions_Status",
    "[Status] IN ('Submitted', 'Graded', 'Late')"
);
```

This means that the `Status` column can contain only:

```text
Submitted
Graded
Late
```

However, Lab 10 introduces a new status called:

```text
Pending
```

---

## Update `CourseHubDbContext.cs`

Find the existing `Submission` configuration inside:

```csharp
OnModelCreating()
```

Update it as follows:

```csharp
modelBuilder.Entity<Submission>(entity =>
{
    entity.Property(s => s.Status)
        .HasMaxLength(50)
        .IsRequired()
        .HasDefaultValue("Pending");

    entity.HasCheckConstraint(
        "CK_Submissions_Status",
        "[Status] IN ('Pending', 'Submitted', 'Graded', 'Late')"
    );
});
```


| Status | Meaning |
|---|---|
| `Pending` | Student has not submitted yet |
| `Submitted` | Student has submitted the assignment |
| `Graded` | Faculty has evaluated the submission |
| `Late` | Student submitted after the deadline |

---


#Part B — Automatically Create Pending Submissions

# Q2 — Create Pending Submissions Automatically

## Requirement

When faculty creates an assignment, the system should automatically create a submission record for **every active and non-deleted student**.

The initial status should be:

```text
Pending
```


## Why do we need this?

Suppose there are three students:

```text
Rahul
Amit
Priya
```

Faculty creates:

```text
Assignment 1
```

The system automatically creates:

| AssignmentId | Student | Status |
|---:|---|---|
| 1 | Rahul | Pending |
| 1 | Amit | Pending |
| 1 | Priya | Pending |

Now the system can track every student's submission.

---

# Modify `AssignmentsController`

Modify the `Post()` method.

```csharp
// Creates an assignment and automatically creates
// pending submissions for all active students
[HttpPost]
public async Task<IActionResult> Post(Assignment assignment)
{
    _context.Assignments.Add(assignment);

    await _context.SaveChangesAsync();

    // Get all active and non-deleted students
    var students = await _context.Users
        .Where(u =>
            u.RoleId == 3 &&
            u.IsActive == true &&
            u.IsDeleted == false)
        .ToListAsync();

    // Create a pending submission for every student
    foreach (var student in students)
    {
        var submission = new Submission
        {
            AssignmentId = assignment.AssignmentId,
            StudentId = student.UserId,
            Status = "Pending",
            IsDeleted = false
        };

        _context.Submissions.Add(submission);
    }

    await _context.SaveChangesAsync();

    return StatusCode(201, assignment);
}
```




# Migration

After changing the database configuration:

```powershell
Add-Migration AddSubmissionPendingStatus
Update-Database
```



