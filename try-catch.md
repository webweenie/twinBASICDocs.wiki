# Imitating a Try-Catch #
BASIC doesn't support the Try-Catch method of error handling. However, imitating one is possible, and provides some benefits over the traditional method. For example, using the try-catch method allows you to:
- make all of your procedures more consistent in how they handle errors
- segregate the error handling into a single block of code
- provide for the ability to clean things up prior to exiting the procedure.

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
11        Dim e As ErrObject
12        Dim retVal As Boolean
13    try:
14    On Error GoTo catch
15        For i = 1 To iMax
16            iResult = iResult + i
17            iArray(i) = iResult
18        Next i
19    GoTo finally
20    catch:
21        e.Description = Err.Description
22        e.Number = Err.Number
23        MsgBox("got here with error " & e.Description)
24    finally:
25        MsgBox("got here too")
26        retVal = e.Number > 0
27        Return retVal
28    End Function
```