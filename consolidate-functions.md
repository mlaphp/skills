# Consolidate Functions Into Classes

Guide the user through converting standalone PHP functions into static methods on classes, one function at a time. This enables autoloading and improves testability. Pause for user confirmation between each step.

## Process

### Step 1: Identify a Function

Help the user find a single standalone function to convert. Search for `function` definitions in included files (not class methods). Prefer functions that have **no dependencies on other standalone functions** — these are the easiest to extract first. Functions that call other standalone functions should be deferred until their dependencies have already been converted.

### Step 2: Create a Refactoring Branch

Create a new branch for this function extraction. If this is not the first function being converted, branch from the most recent branch in the refactoring series so that branches are sequentially dependent.

### Step 3: Create or Identify the Target Class

Either create a new class file (with a name derived from the function's purpose) or identify an existing class where this function belongs. Place the class in the central class directory using PSR-4 naming.

If the original function file does not declare `strict_types`, the new class file should not either. Match the strictness of the source.

### Step 4: Move the Body to a Static Method

Create a `public static` method on the target class with the function's body code. Rename the method as appropriate (e.g., `db_query` becomes `Db::query`).

If the original function does not include typehints, do not add them to the new static method signature. Instead, add `@param` and `@return` docblock annotations to document the expected types.

**Important:** Leave the original function in place. Replace its body with a call to the new static method. For example:

```php
function db_query($query_string)
{
    return Db::query($query_string);
}
```

This keeps all existing call sites working immediately.

### Step 5: Write a Test

Create a unit or integration test for the new static method. Confirm the test passes before proceeding.

### Step 6: Replace Function Calls with Static Method Calls

Perform a project-wide search for all uses of the old function name, including but not limited to direct calls. PHP allows string callables (e.g., `'db_query'` passed to `array_map` or `call_user_func`), so string references may need to be replaced as well (e.g., `'Db::query'` or `[Db::class, 'query']`). Convert each usage from the old function to the new static method.

### Step 7: Verify Call Site Replacements

Run the existing test suite (if any) and attempt to browse to pages that use the function to verify everything still works. The wrapper function is still in place as a safety net, so any missed call sites will still function — this is the ideal time to catch missed replacements.

### Step 8: Remove the Original Function

Once all call sites have been verified, remove the now-unused wrapper function from the original file.

### Step 9: Spot Check

Run the test suite again and attempt to browse to affected pages to confirm nothing broke after removing the wrapper. Remind the user to also manually test affected files for "undefined function" errors.

### Step 10: Commit, Push, and Submit PR

Commit the changes, push the branch, and create a pull request targeted to merge into the previous branch in the function refactoring series (or the main branch if this is the first).

### Step 11: Check the Function Definition File

If the original function definition file still has functions in it, ask the user to pick the next function to convert (which may be in the same file or a different one). Return to Step 1.

If the file is empty of function definitions but still contains executable logic, leave the file and its `include` statements in place. Exit the process and advise the user to review the remaining logic in the file; when that logic has been removed, they can delete the file and remove all its `include`/`require` references.

If the file is now empty of both function definitions and executable logic, continue to Step 12.

### Step 12: Create a Branch for `include` Removal

Create a new branch from the most recent branch in the refactoring series.

### Step 13: Remove `include` Statements

Search for and remove all `include`/`require` statements throughout the codebase that loaded the now-empty function definition file. Remove the empty file itself.

### Step 14: Spot Check

Run the test suite and attempt to browse to affected pages to confirm nothing broke after removing the `include` statements.

### Step 15: Commit, Push, and Submit PR

Commit the changes, push the branch, and create a pull request targeted to the previous branch in the refactoring series.

Return to Step 1.
