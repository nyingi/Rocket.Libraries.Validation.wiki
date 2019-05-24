# Rocket.Libraries.Validation
A Functional C# validation library

# What It Is
This is a simple library that allows you to organize validation rules and then evaluate the rules during runtime with an exception getting throw if any of the rules, fails.

# Why Use a Library?
Well first off, GiGo - validation can be very mundane but it is essential in all serious applications.

I found myself writing a forest of __*if-elseif-else*__ or __*switch blocks*__ to handle validation.

While these conditional blocks work, they tend to get more unreadable and more unmaintainable with the number of checks required.

Worse still while working in a team, there wasn't a consistent way of that team members were using to validate and hence checks were peppered all over code in various flavours. 

Clearly not ideal

# How It Works
Consider the following business logic, you wish to persist information about a student to a database, and the rules below must be enforced.
1. Student's date of birth must be entered.
1. Student's date of birth cannot be a future date.
1. Student must be at least 18 years old.
1. Student's admission date must be entered.
1. Student's admission date cannot be before the date of birth.
1. Student's admission date cannot be a future date.

## Possible Solutions
1. ### If-ElseIf-Else
```csharp
///<Summary>Method to validate student before saving</Summary>
///<Returns>Error message if any or string.Empty if no errors</Returns>
private string GetValidationError(Student student)
{
    private string GetValidationError(Student student)
{
    if(student == null)
    {
        return "No student record provided";
    }
    else if(student.DateOfBirth == default)
    {
        return "Date of birth not provided";
    }
    else if(student.DateOfBirth > DateTime.Now.AddYears(-18))
    {
       return "Student must be at least 18 years old";
    }
    else if(student.AdmissionDate == default)
    {
        return  "No admission date provided";
    }
    else if(student.AdmissionDate < student.DateOfBirth)
    {
        return "Student cannot be admitted before they are born";
    }
    else
    {
        return string.Empty;
    }    
}

///<Summary>Saves students if validation was successful
private void SaveStudent(Student student)
{
    var validationError = GetValidationError(student);
    if(String.IsNullOrEmpty(validationError) == false)
    {
        throw new Exception(validationError);
    }
    else
    {
       //Student object is valid, saving code goes here
    }
}
```
### Weaknesses in above code
1. [Code Complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity) is quite high, reading this code and mentally walking through all the possible paths, is both taxing and error prone.
1. Method _'GetValidationError'_ for the purposes of this example has been written to be ambiguous in that it doesn't feature an _else_ block
