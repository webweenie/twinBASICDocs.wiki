# Imitating a Try-Catch #
BASIC doesn't support the Try-Catch method of error handling found in some of the newer languages. However, imitating one is possible, and provides some benefits over the traditional method. For example, using the try-catch method allows you to:
- make all of your procedures more consistent in how they handle errors.
- segregate the error handling into a single block of code for each procedure.
- allow you to easily retry if something fails and you can fix it.
- provide for the ability to clean things up prior to exiting the procedure.

When implementing this method, you won't write any subroutines, except for your event handlers. Everything you would normally write as a subroutine will be written as a function that will return True if everything was successful and False if it wasn't.

Below is an explanation for each line of code in the code block you will find lower on the page. To get started, read the notes below while you examine each line of code.

1. make sure your form is named "form" so this form.load event will be raised..
1. just as part of our example, we will create a variable to hold the results from our function.
1. then we will show a message box that will display True if the function completed successfully, or False if it failed.
1. of course we need to end the subroutine.
1. just a blank line to make it easier to read.
1. the function declaration, you will declare it to suit your needs, but make it have a return value type of boolean.
1. we will declare an array so we can intentionally go out of bounds and cause an error.
1. we need a loop counter
1. a place to hold our data we are working on
1. the max value for our loop will be the upper bounds of the array plus one. This will let us cause an error
1. just another blank line to make it easier to read
1. the "try" followed by a colon creates a label that we can return to with the GoTo statement. You won't always need a try label but it is useful if you want to attempt to remedy the problem that caused the error and try again. So, always putting it in makes it always available and makes your functions more consistent.
1. The On Error statement causes execution to go to the "catch" label, which is located on line 20. When we create the error on line 17, the program will jump to the "catch" label on line 20.
1. we start our loop
1. do some meaningless work
1. and then attempt to put the results into the array. But...we set iMax to make the loop go one more time than there are elements in the array, so on the last time through the loop, we will get an error.
1. move on to the next element in the array by looping back to the top of the For-Next loop
1. if we get to this row, we didn't get an error, so we want to jump past the error handling code and do run our cleanup
1. this row is the label for our error handling code. When we get an error, our program will jump to here.
1. we create an object to hold the error information. We need to do this because if we cause another error while we are trying to resolve the problem, we will lose the original error information.
1. save the error description into the error variable
1. save the error number into the error variable
1. display a message box so we know we got here. In a real application this is where you would put the code to fix the problem and then try again, if possible.
1. the "finally" label marks the line where execution will jump to if everything completes successfully. But, if an error has occurred, we will still run this code to clean things up before we exit.
1. we are going to display a message so we know we got here, but in a real application you might set all of your object variables to nothing instead
1. return the correct boolean value
1. end the function

### Code with line numbers ###

The numbered list above maps to the line numbers below.

```vb
01    Private Sub Form_Load() Handles Form.Load
02        Dim fWasItAnError As Boolean = ErrorHandlingTest()
03        MsgBox(fWasItAnError)
04    End Sub
05
06    Function ErrorHandlingTest() As Boolean
07        Dim iArray(4) As Long
08        Dim i As Long
09        Dim iResult As Long
10        Dim iMax As Long = UBound(iArray) + 1
11
12    try:
13    On Error GoTo catch
14        For i = 1 To iMax
15            iResult = iResult + i
16            iArray(i) = iResult
17        Next i
18    GoTo finally
19    catch:
20        Dim e As ErrObject
21        e.Description = Err.Description
22        e.Number = Err.Number
23        MsgBox("got here with error " & e.Description)
24    finally:
25        MsgBox("got here too")
26        Return e.Number = 0
27    End Function
```
### Code without line numbers that can be pasted into a new, empty project for you to try ###

After you have read the description above, you can try it yourself by pasting the code below into the Form code window of a new Standard EXE project.

```vb
    Private Sub Form_Load() Handles Form.Load
        Dim fWasItAnError As Boolean = ErrorHandlingTest()
        MsgBox(fWasItAnError)
    End Sub

    Function ErrorHandlingTest() As Boolean
        Dim iArray(4) As Long
        Dim i As Long
        Dim iResult As Long
        Dim iMax As Long = UBound(iArray) + 1

    try:
    On Error GoTo catch
        For i = 1 To iMax
            iResult = iResult + i
            iArray(i) = iResult
        Next i
    GoTo finally
    catch:
        Dim e As ErrObject
        e.Description = Err.Description
        e.Number = Err.Number
        MsgBox("got here with error " & e.Description)
    finally:
        MsgBox("got here too")
        Return e.Number = 0
    End Function
```
### Clean version to use as a template ###

Below is a clean version of the code you can copy and paste into your project. The line numbers are excluded, as is all of the testing code.

```vb
Function functionTemplate() as Boolean
    try:
    On Error GoTo catch
        'put the code for your procedure here
    GoTo finally
    catch:
        Dim e As ErrObject
        e.Description = Err.Description
        e.Number = Err.Number
        'put your error handling code, including any cleanup needed to retry here.
        'if you are going to retry, make sure
             '1) you don't let yourself get stuck in an infinite loop, and 
             '2) you use the GoTo Try statement below to try again
        'GoTo try
    finally: 
        Return e.Number = 0
End Function
```