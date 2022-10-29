# twinBASIC Methods #
A method is an action that an object can perform. For example, the SetFocus method of the TextBox control will move the input cursor to the textbox so the user can enter data into it.

---

## <a id="additem"></a>AddItem ##
> ### Inputs ###
> - Value - [String](types#string)
> - Index - [Variant](types#variant)
> #### Outputs ####
> None
>
> The AddItem method adds a new item to a collection object. The Value parameter represents the string to display in the control. The Index is a zero-based index that represents the position in the control in which to insert the new item. **Note**: the index can be any numeric data type but only the integer portion is used. A string that evaluates to a number is also accepted. If a number larger than the last existing index plus one is used, the item will not be added.
>
> #### DriveListBox, DirListBox, FileListBox ####
> The AddItem method is not implemented and will raise an error if called.
>

## <a id="changehdc"></a>Change HDC ##
> ### Inputs ###
> - hdc - [Long](types#long)
> - hwnd - [Long](types#long)
> - rootwindowelement - [RootWindowElement](types#rootwindowelement)
> - picture - [StdPicture](types#stdpicture)
> - owner - [Object](types#object)
> ### Outputs ###
> -
>
> The ChangeHDC method...
>

## <a id="Circle Method"></a>Circle ##
> The Circle method...
>

## <a id="Clear Method"></a>Clear ##
> ### Inputs ###
> None
> #### Outputs ####
> None
> 
> #### Collection Controls ####
>
> The Clear method removes all items from a collection. To remove a single item, use the Remove method of the individual item.
>
> #### Clipboard, ComboBox, and ListBox Controls ####
> 
> Clears the contents of the control. For the ComboBox and ListBox that are bound to a data source, the clear method is not available.
> 
> #### Data Object ####
>
> The Clear method deletes the contents of a DataObject 
>  
> #### Err Object ####
>
> Explicitly clears the data object.
> 
## <a id="clearlog Method"></a>ClearLog ##
> The ClearLog method...
>

## <a id="cls"></a>Cls ##
> The Cls method...
>

## <a id="copybuffertodc"></a>CopyBufferToDC ##
> ### Inputs ###
> - hdc - [Long](types#long)
> ### Outputs ###
> -
>
> The CopyBufferToDC method...
>

## <a id="createbackbrush"></a>CreateBackbrush ##
> ### Inputs ###
> - Color - [Long](types#long)
> ### Outputs ###
> - [Long](types#long)
> 
> The CreateBackbrush method...
> 

## <a id="createdeferreddispatchwrapper"></a>CreateDeferredDispatchWrapper ##
> ### Inputs ###
> - Object - [Object](types#object)
> ### Outputs ###
> - [Object](types#object)
> 
> The CreateDeferredDispatchWrapper method...
> 

## <a id="createrootwindowelement"></a>CreateRootWindowElement ##
> ### Inputs ###
> - _ControlContext - [IUnknown](types#iunknown)
> - ClassName - [String](types#string)
> - Caption - [String](types#string)
> - WindowStyles - [Long](types#long)
> - ExtendedStyles - [Long](types#long)
> - SubClass - [Boolean](types#boolean) (Optional, False)
> ### Outputs ###
> - [WindowElement](types#windowelement)
> 
> The CreateRootWindowElement method...
> 

## <a id="drag"></a>Drag ##
> ### Inputs ###
> - Action - [DragAction](constants#dragaction)
> ### Outputs ###
> None
>
> The Drag method begins, cancels, or ends a drag operation.
>

## <a id="endmousecapture"></a>EndMouseCapture ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The EndMouseCapture method...
>

## <a id="getfontmetrics"></a>GetFontMetrics ##
> ### Inputs ###
> None
> ### Outputs ###
> - [TextMetric](types#textmetric)
> 
> The GetFontMetrics method...
> 

## <a id="getlastlog"></a>GetLastLog ##
> ### Inputs ###
> None
> ### Outputs ###
> - [String](types#string)
> 
> The GetLastLog method...
> 

## <a id="getnodefromhandle"></a>GetNodeFromHandle ##
> ### Inputs ###
> Handle - [LongPtr](types#longptr)
> ### Outputs ###
> - Node
> 
> The GetNodeFromHandle method...
> 

## <a id="getobjptrfromhandle"></a>GetObjPtrFromHandle ##
> ### Inputs ###
> Handle - [LongPtr](types#longptr)
> ### Outputs ###
> - [Long](types#long)
> 
> The GetObjPtrFromHandle method...
> 

## <a id="getvisiblecount"></a>GetVisibleCount ##
> ### Inputs ###
> None
> ### Outputs ###
> - [Long](types#long)
>
> The GetVisibleCount Method method...
>

## <a id="handleattributeschange"></a>HandleAttributesChange ##
> ### Inputs ###
> None
> ### Outputs ###
> None
>
> The HandleAttributesChange method...
>

## <a id="handlepathchange"></a>HandlePathChange ##
> ### Inputs ###
> None
> ### Outputs ###
> None
>
> The HandlePathChange method...
>

## <a id="handlepatternchange"></a>HandlePatternChange ##
> ### Inputs ###
> None
> ### Outputs ###
> None
>
> The HandlePatternChange method...
>

## <a id="hittest"></a>HitTest ##
> ### Inputs ###
> - x - [Single](types#single)
> - y - [Single](types#single)
> ### Outputs ###
> - Node
>
> The HitTest method...
>

## <a id="initialize"></a>Initialize ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The Initialize method...
>

## <a id="initializedefaultvalue"></a>InitializeDefaultValue ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The InitializeDefaultValue method...
>





## <a id="isinrect"></a>IsInRect ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The IsInRect method...
>

## <a id="internalraiseresize"></a>InternalRaiseResize ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The InternalRaiseResize method...
>

## <a id="line"></a>Line ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The Line method...
>

## <a id="move"></a>Move ##
> ### Inputs ###
> - Left - [Single](types#single)
> - Top - [Variant](types#variant)
> - Width - [Variant](types#variant) 
> - Height - [Variant](types#variant)
> ### Outputs ###
> None
> 
> The Move method is used to move a control within its container. It can also, optionally, resize the control at the same time.
> 
> **Note**: Left is a required parameter. The remaining parameters are optional.

## <a id="oledrag"></a>OLEDrag ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The OLEDrag method...
>

## <a id="paintpicture"></a>PaintPicture ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The PaintPicture method...
>

## <a id="PSet Method"></a>PSet Method ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The PSet Method method...
>

## <a id="refresh"></a>Refresh ##
> ### Inputs ###
> None
> ### Outputs ###
> None
> 
> #### User Interface Controls ####
>
> The Refresh method causes the control to repaint itself on the screen. This is rarely needed as most controls repaint automatically.
>
> #### Data and Filesystem Controls ####
>
> Calling the Refresh method on data and filesystem controls will cause them to refresh their data. This might be necessary if the data or files could have changed.
>

## <a id="removeitem"></a>RemoveItem ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The RemoveItem method...
>

## <a id="scale"></a>Scale ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The Scale method...
>

## <a id="schedulecallback"></a>ScheduleCallback ##
> ### Inputs ###
> None
> ### Outputs ###
> None
> 
> The ScheduleCallback method..
>

## <a id="selecteditem"></a>SelectedItem ##
> ### Inputs ###
> None
> ### Outputs ###
> None
> 
> The SelectedItem method.
>

## <a id="setfocus"></a>SetFocus ##
> ### Inputs ###
> None
> ### Outputs ###
> None
> 
> The SetFocus method causes the keyboard input to be directed at the control.
>

## <a id="showwhatsthis"></a>ShowWhatsThis ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The ShowWhatsThis method...
>

## <a id="sortnowinternal"></a>SortNowInternal ##
> ### Inputs ###
> None
> ### Outputs ###
> None
> 
> The SortNowInternal method...
>

## <a id="startlabeledit"></a>StartLabelEdit ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The StartLabelEdit Method method...
>

## <a id="stepit"></a>StepIt ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The StepIt method...
>

## <a id="subclasswindowelement"></a>SubClassWindowElement ##
> ### Inputs ###
> - hWnd - [Long](types#long)
> ### Outputs ###
> - [IUnknown](types#iunknown)
> 
> The SubClassWindowElement method...
>

## <a id="syncdirs"></a>SyncDirs ##
> ### Inputs ###
> - Path - [String](types#string)
> - ForceRefresh - [Boolean](types#boolean) - When set to true, forces a refresh of the [DirListBox](controls#dirlistbox)control. This is not normally necessary.
> - ChangeSelected - [Boolean](types#boolean) - When set to true, forces the [DirListBox](controls#dirlistbox) to select the folder specified in the Path property. 
> ### Outputs ###
> None
> 
> The SyncDirs method changes the folder shown in the [DirListBox](controls#dirlistbox).
>

## <a id="syncdrives"></a>SyncDrives ##
> ### Inputs ###
> None
> ### Outputs ###
> None
> 
> The SyncDrives method...
>

## <a id="syncfiles"></a>SyncFiles ##
> ### Inputs ###
> - 
> ### Outputs ###
> - 
> 
> The SyncFiles method...
>

## <a id="TextHeight Method"></a>TextHeight Method ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The TextHeight Method method...
>

## <a id="TextWidth Method"></a>TextWidth Method ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The TextWidth Method method...
>

## <a id="zorder"></a>ZOrder ##
> ### Inputs ###
> -
> ### Outputs ###
> -
>
> The ZOrder method...
>