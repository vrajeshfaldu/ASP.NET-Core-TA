# Lab 10 — CRUD Using EF Core — II

## Overview

In this lab, we add **advanced functionality** to the CourseHub application using Entity Framework Core.

The main concepts covered are:

1. Soft Delete
2. Active / Inactive Users
3. User Registration
4. User Login
5. User Logout
6. Assignment Evaluation
7. Submission Status
8. Automatically Creating Pending Submissions
9. Migration and Database Updates

---

# Part A — Advanced User Functionality

## Q1(A) — Soft Delete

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

### Simple Understanding

Think of soft delete like **putting a file in the Recycle Bin**.

The file still exists, but the application treats it as deleted.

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

### Flow

```text
DELETE /api/Users/soft/5
          ↓
Find user
          ↓
User exists?
     ↓ Yes       ↓ No
Continue       404 not found
     ↓
IsDeleted = true
     ↓
SaveChangesAsync()
     ↓
200 OK
```

### Important Point

We are **not** doing:

```csharp
_context.Users.Remove(user);
```

because that would permanently delete the record.

---

# Q1(B) — Active / Inactive User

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
public async Task<IActionResult> ChangeActiveStatus(
    int id,
    bool isActive)
{
    var user = await _context.Users.FindAsync(id);

    if (user == null)
        return NotFound();

    user.IsActive = isActive;

    await _context.SaveChangesAsync();

    return Ok(user);
}
```

### Example Request

```text
PUT /api/Users/active/5?isActive=false
```

This changes User `5` to inactive.

### Understanding

There are two different concepts:

```text
IsDeleted
    ↓
Is the record logically deleted?

IsActive
    ↓
Can the user currently use the application?
```

For example:

```text
User A
IsDeleted = false
IsActive = true
→ Normal active user

User B
IsDeleted = false
IsActive = false
→ Existing but inactive user

User C
IsDeleted = true
IsActive = false
→ Logically deleted user
```

---

# Q1(C) — User Registration

## What is User Registration?

Registration means creating a new user account.

The user provides information such as:

- Full Name
- Email
- Password

The information is then stored in the `Users` table.

## Registration Flow

```text
User enters details
        ↓
Check whether email already exists
        ↓
Email already exists?
    ↓ Yes       ↓ No
  Conflict    Create user
                 ↓
        IsActive = true
        IsDeleted = false
                 ↓
          Save to database
                 ↓
             201 Created
```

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



# Q1(D) — Login

## What is Login?

The user provides:

- Email
- Password

The application checks:

1. Does the user exist?
2. Is the user deleted?
3. Is the user active?
4. Is the password correct?

## Login Flow

```text
Email + Password
       ↓
Find user
       ↓
Check password
       ↓
Check IsDeleted
       ↓
Check IsActive
       ↓
Valid?
   ↓ Yes       ↓ No
  200 OK      401
```

## Controller Code

```csharp
// Checks the user's email and password and performs login
[HttpPost("login")]
public async Task<IActionResult> Login(
    string email,
    string password)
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

### Result

```text
Valid user
   ↓
200 OK

Invalid credentials
   ↓
401 Unauthorized

Inactive user
   ↓
401 Unauthorized
```

---

# Q1(E) — Logout

## What is Logout?

Logout means ending the user's authenticated session.


## Controller Code

```csharp
// Performs logout and returns a logout success message
[HttpPost("logout")]
public IActionResult Logout()
{
    return Ok("Logout successful.");
}
```

## Understanding

In this simple implementation:

```text
POST /api/Users/logout
        ↓
Logout()
        ↓
200 OK
```

# Q1(F) — Assignment Evaluation

## What is Assignment Evaluation?

After a student submits an assignment, faculty can evaluate the submission.

Faculty can provide:

- Marks
- Remarks
- Status
- Evaluation date

For example:

| SubmissionId | MarksObtained | Status |
|---|---:|---|
| 1 | 85 | Graded |

## Evaluation Flow

```text
Student submits assignment
          ↓
Faculty evaluates
          ↓
Enter marks
          ↓
Enter remarks
          ↓
Status = Graded
          ↓
GradedAt = Current UTC Time
          ↓
Save to database
```

## Controller Code

Add this method to `SubmissionsController`.

```csharp
// Evaluates a student's assignment submission
[HttpPut("evaluate/{id}")]
public async Task<IActionResult> Evaluate(
    int id,
    int marks,
    string remarks)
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

# Q1(G) — Submission Status

## What is Submission Status?

`Status` tells us the current state of a student's submission.

For this lab, there are four valid statuses:

| Status | Meaning |
|---|---|
| `Pending` | Student has not submitted yet |
| `Submitted` | Student has submitted |
| `Graded` | Faculty has evaluated |
| `Late` | Student submitted late |

## Submission Flow

```text
Assignment Created
       ↓
Pending
       ↓
Student submits
       ↓
Submitted
       ↓
Faculty evaluates
       ↓
Graded
```


# Q1(H) — Change Submission Status

## Why Change Status?

Sometimes the application needs to change the submission status manually.

For example:

```text
Pending → Submitted
Submitted → Graded
```

## Controller Code

```csharp
// Changes the status of a student's assignment submission
[HttpPut("status/{id}")]
public async Task<IActionResult> ChangeStatus(
    int id,
    string status)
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

Therefore, we must update the check constraint to allow `Pending`.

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

---

## Why Do We Need These Changes?

There are **two important changes**.

### 1. Change the Default Status

Previously, the default status was:

```csharp
.HasDefaultValue("Submitted");
```

Now it should be:

```csharp
.HasDefaultValue("Pending");
```

### Why?

When a faculty member creates an assignment, the system automatically creates a submission record for every student.

At that time, the student has **not submitted the assignment yet**.

Therefore, the initial status should be:

```text
Pending
```

The flow is:

```text
Faculty creates assignment
          ↓
Submission is automatically created
          ↓
Student has not submitted yet
          ↓
Status = Pending
```

---

### 2. Update the Check Constraint

The old constraint was:

```csharp
"[Status] IN ('Submitted', 'Graded', 'Late')"
```

It did not allow `Pending`.

The new constraint is:

```csharp
"[Status] IN ('Pending', 'Submitted', 'Graded', 'Late')"
```

Now the database allows four valid statuses:

| Status | Meaning |
|---|---|
| `Pending` | Student has not submitted yet |
| `Submitted` | Student has submitted the assignment |
| `Graded` | Faculty has evaluated the submission |
| `Late` | Student submitted after the deadline |

---

## Default Value vs Check Constraint

These two configurations have different purposes.

### `HasDefaultValue()`

```csharp
.HasDefaultValue("Pending");
```

It defines the **automatic starting value** when no status is provided.

```text
No Status Provided
       ↓
Default Value
       ↓
Pending
```

### `HasCheckConstraint()`

```csharp
entity.HasCheckConstraint(
    "CK_Submissions_Status",
    "[Status] IN ('Pending', 'Submitted', 'Graded', 'Late')"
);
```

It defines the **allowed values** for the `Status` column.

```text
Status
  ↓
Is it Pending?
Is it Submitted?
Is it Graded?
Is it Late?
  ↓
Yes → Allow
No  → Reject
```

### Easy Way to Remember

> **Default Value = What value should be used automatically?**

> **Check Constraint = Which values are allowed?**

---

## Submission Status Flow

```text
Pending
   ↓
Student submits assignment
   ↓
Submitted
   ↓
Faculty evaluates
   ↓
Graded
```

If the student submits after the deadline:

```text
Pending
   ↓
Late
```

---

## Update the Database

After changing the EF Core configuration, create a new migration:

```powershell
Add-Migration AddSubmissionPendingStatus
```

Then apply the migration to the database:

```powershell
Update-Database
```

### Migration Flow

```text
Change CourseHubDbContext.cs
          ↓
Add-Migration
          ↓
Migration Created
          ↓
Update-Database
          ↓
Database Updated
```

---

## Quick Revision

```text
OLD DEFAULT
Submitted

NEW DEFAULT
Pending
```

```text
OLD ALLOWED STATUS
Submitted
Graded
Late
```

```text
NEW ALLOWED STATUS
Pending
Submitted
Graded
Late
```

### Remember

```text
HasDefaultValue()
        ↓
Automatic starting value

HasCheckConstraint()
        ↓
Allowed values
```
# Part B — Automatically Create Pending Submissions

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


---

# Part C — Database Configuration

## Q3 — Submission Default Status

The `Submission.Status` property should have:

```text
Pending
```

as its default value.

If the existing configuration is:

```csharp
modelBuilder.Entity<Submission>()
    .Property(s => s.Status)
    .HasDefaultValue("Submitted");
```

change it to:

```csharp
// Sets Pending as the default submission status
modelBuilder.Entity<Submission>()
    .Property(s => s.Status)
    .HasDefaultValue("Pending");
```

## Why?

Because a newly created submission should initially be:

```text
Pending
```

The student has not submitted the assignment yet.

---

# Q4 — Update Submission Check Constraint

The database may have a check constraint such as:

```csharp
modelBuilder.Entity<Submission>()
    .ToTable(t => t.HasCheckConstraint(
        "CK_Submission_Status",
        "Status IN ('Submitted', 'Graded', 'Late')"));
```

This does **not** allow:

```text
Pending
```

Therefore, update it to:

```csharp
// Allows all valid submission statuses
modelBuilder.Entity<Submission>()
    .ToTable(t => t.HasCheckConstraint(
        "CK_Submission_Status",
        "Status IN ('Pending', 'Submitted', 'Graded', 'Late')"));
```

## Understanding Check Constraint

A check constraint tells SQL Server:

> Only allow values that satisfy this condition.

Allowed:

```text
Pending
Submitted
Graded
Late
```

Not allowed:

```text
ABC
XYZ
Completed
```


# Part E — Migration

create a migration.

## Step 1 — Add Migration

Package Manager Console:

```powershell
Add-Migration AddSubmissionPendingStatus
```

## Step 2 — Update Database

```powershell
Update-Database
```



