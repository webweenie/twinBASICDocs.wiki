# twinBASIC Properties #
A property is an attribute of an object. Objects, such as controls, can have any number of attributes which can be set by using the appropriate property. For example, the TextBox control has a Text property that allows the TextBox to be populated.

Properties are accessed using dot notation, as shown in the example below, which sets the text property of the Text1 object to the string, Hello World!:
```vb
Text1.text = "Hello World!"
```

Properties can also be used on the other side of the equal sign. For example, the contents of a TextBox can be loaded into a variable for further processing:
```vb
Dim strMyText as String = Text1.text
```

## <a id="alignment"></a>Alignment ##
> ### Data Type ###
> - [vbAlignment](constants#alignment)
>
> #### CheckBox and RadioButton ####
> Justifies the part of the CheckBox or RadioButton the user interacts with to the right or left of the caption text. 
>
> **Note**: The CheckBox and RadioButton only support the values for Left and Right. Assigning a value of Center will cause the control to be set to Left justification.
>

## <a id="anchors"></a>Anchors ##
> ### Data Type ###
> - [Boolean](types#boolean)
> ### Description ###
> There are four anchor properties, Left, Top, Right, and Bottom. Anchors the object to one or more of the container boundaries. For example, anchoring an object to the bottom and right will cause the object to remain the same distance from the bottom and right of the container as the container is resized.
>
> **Note:** The Anchors property must be set using the properties window on the form builder page. It is read-only in code at runtime.

## <a id="appearance"></a>Appearance ##
> ### Data Type ###
> - [AppearanceConstants](constants#appearance)
> ### Description ###
> Gets and sets the appearance of the object. There are two possible values, vbAppear3d and vbAppearFlat.
> 

## <a id="BackColor"></a><a id="ForeColor"></a>BackColor, ForeColor ##
> ### Data Type ###
> - [Long](types#long)
> ### Description ###
> Gets and sets the backcolor or foreground color property. The background and foreground colors can be set in the form property window or at runtime by using the RGB function. For example, to set the background color of an object with the name "object", the following code could be used:
> ```vb
> object.backgroundcolor = rgb(255,0,0) will set the background color to red.
> ```
> 

## <a id="BorderStyle"></a>BorderStyle ##
> ### Data Type ###
> - dependent on the control
>
> The BorderStyle property sets and gets the border style of the control.
>
> #### ComboBox, Label, PictureBox, TextBox, OLE, Frame, FileBox, DirectoryBox, and TreeView ####
> - [controlborderstyleconstants](constants#ControlBorderStyleConstants)
> The BorderStyle property is read-only at runtime and can only be set in the property window on the form designer tab.
> #### Line and Shape ####
> - [borderstyleconstants](constants#borderstyleconstants)

## <a id="BorderWidth"></a>BorderWidth ##
> ### Data Type ###
> -
>
> The BorderWidth Property...
>

## <a id="cancel"></a>Cancel ##
> ### Data Type ###
> - [Boolean](types#boolean)
>
> The Cancel property
>

## <a id="caption"></a>Caption ##
> ### Data Type ###
> - [String](types#string)
> ### Description ###
> Gets and sets the caption text. The caption is the text that is displayed on the control.
> 

## <a id="causesvalidation"></a>CausesValidation ##
> ### Data Type ###
> - [Boolean](types#boolean)
> ### Description ###
> Gets and sets the...
> 

## <a id="default"></a>Default ##
> ### Data Type ###
> - [Boolean](types#boolean)
> ### Description ###
> Gets and sets the...
> 

## <a id="disabledPicture"></a>DisabledPicture ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="dock"></a>Dock ##
> ### Data Type ###
> - [DockMode](constants#dockmode)
> ### Description ###
> Gets and sets the Dock property. The object can be undocked, docked against any one container edge, or set to fill the entire container.
> 

## <a id="downPicture"></a>DownPicture ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="dragIcon"></a>DragIcon ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="dragMode"></a>DragMode ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="drawMode"></a>DrawMode ##
> ### Data Type ###
> - [DrawModeConstants=(constants#drawmodeconstants)
> ### Description ###
> Gets and sets the draw mode of a graphical object that determines the appearance of a shape or line object or another control when the graphics method is applied to it. Setting this property (and applying the graphics method, if applicable) will cause trueBASIC to analyze every pixel in the object and perform a bitwise operation against it, as defined by the property. For example, selecting vbMergePen (15) will merge the color of each pixel with the color defined by the ForeColor property. If the ForeColor is red (rgb(255,0,0)) each pixel in the control will become more red than it was prior to the operation. Because the operation is acted upon the pixel colors in the control at runtime, some of the DrawModeConstants are unpredictable unless the graphical state of the control is fixed at design-time.
> 

## <a id="enabled"></a>Enabled ##
> ### Data Type ###
> - [Boolean](types#boolean)
> ### Description ###
> Gets and sets the Enabled property. The Enabled property enables or disables the object. Disabling the object keeps the object visible but disables it and usually turns it grey.
> 

## <a id="FontBold"></a><a id="FontItalic"></a><a id="FontStrikethru"></a><a id="FontUnderline"></a>FontBold, FontItalic, FontStrikethru, FontUnderline ##
> ### Data Type ###
> - [Boolean](types#boolean)
>
> The FontBold, FontItalic, FontStrikethru, FontUnderline properties are all read/write at runtime and turn the various font effects on or off.
>

## <a id=fontname"></a>FontName ##
> ### Data Type ###
> - [String](types#string)
>
> The FontName property can get or set the font for the text that displays in a control. If the font named in the FontName property does not exist on the user's computer, the default font will be used.
>

## <a id="fontsize"></a>FontSize ##
> ### Data Type ###
> - [Single](types#single)
>
> The FontSize property sets and gets the size of the font for the text in the control, in points. 
>

## <a id="height"></a><a id="width"></a>Height and Width ##
> ### Data Type ###
> - [Double](types#double)
> ### Description ###
> Gets and sets the height or width, in pixels, of the object.
> 

## <a id="Index"></a>Index ##
> ### Data Type ###
> -
>
> The Index property...
>

## <a id="IntegralHeight"></a>IntegralHeight ##
> ### Data Type ###
> - [Boolean](types#boolean)
>
> The IntegralHeight property determines if the height of the object should be autosized, based upon the number of data rows in the list. Setting the property to True tells the control to automatically resize if necessary. The control's size will be fixed if the property is set to False.
>
> **Note**: the IntegralHeight property is read-only during runtime. Use the property window on the form designer to set the property.
>

## <a id="ItemData"></a>ItemData ##
> ### Data Type ###
> - [Long](types#long)
>
> ### Parameters ###
> - Index: [Long](types#long)
>
> The ItemData property holds extra data tied to the ListData. For example, if you want to populate a ComboBox with a list of people, you could save each person's identifying key in the ItemData. You can then access the person's key using the example code below.
>
```vb
Dim SelectedKey As Long = Combo1.ItemData(Combo1.ListIndex)
```
>

## <a id="left"></a><a id="top"></a>Left and Top ##
> ### Data Type ###
> [Double](types#double)
> ### Description ###
> Gets and sets the left or top position of the object, relative to the container, in pixels.
> 

## <a id="List"></a>List ##
> ### Data Type ###
> - [String](type#string)
> 
> ### Parameters ###
> - Index: [Long](types#long)
>
> 
> The List property is the array of data that populates the control.
>

## <a id="Locked"></a>Locked ##
> ### Data Type ###
> -
>
> The Locked property sets or gets the edit status of the control. A locked control is visible, but cannot be edited through the user interface. **Note**: this is different than the disabled property which modifies how the contol looks, in addition to disabling it.
>

## <a id="maskcolor"></a>MaskColor ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="maskicon"></a>MaskIcon ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="mousepointer"></a>MousePointer ##
> ### Data Type ###
> - [MousePointerConstants](constants#MousePointerConstants)
> ### Description ###
> MousePointerConstant property. Gets and sets the look of the mouse pointer when the mouse is over the object.
> 

## <a id="Name"></a>Name ##
> ### Data Type ###
> - [String](types#string)
>
> The Name property is a unique name that identifies the object to the owner of the object. Names for Forms must be unique across the entire application. Names for controls must be unique within the form (class). The name is used to an object when invoking methods and properties, as shown in the code below in which the Text property for an object named "Text1" is being set to the string, "Hello World".
```vb
Text1.Text = "Hello World"
```
>

## <a id="oledropmode"></a>OLEDropMode ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="picture"></a>Picture ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="pattern"></a>Pattern ##
> ### Data Type ###
> - [String](types#string)
> ### Description ###
> Gets and sets the file search pattern for a FileListBox. The search pattern describes the 
> 

## <a id="righttoleft"></a>RightToLeft ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="Sorted"></a>Sorted ##
> ### Data Type ###
> -
>
> The Sorted Property sets and gets a boolean value indicating whether the elements of a control are sorted alphabetically automatically.
> **Note**: The Sorted property is read-only during run-time and can only be set on the properties window on the form designer.

## <a id="Style"></a>Style ##
> ### Data Type ###
> - dependent on the control
>
> The Style property sets or gets a value that determines the behavior of the control and how it will display its data.
>
> #### ComboBox ####
> Data Type: [ComboBoxConstants](constants#comboboxconstants)
>
> The ComboBox can be set to hide the dropdown until it is opened by the user, show the dropdown all of the time, or to only allow a selection from the list.
>
> #### CommandButton ####
> Data Type: [ButtonConstants](constants#buttonconstants)
> 
> The CommandButton can be set to act like a standard CommandButton, or as a toggle.
>
> #### ListBox ####
> Data Type: [ListBoxConstants](constants#listboxconstants)
> 
> The ListBox can be set to just show the text, like a standard listbox, or with a checkbox next to each item.

## <a id="tabindex"></a>TabIndex ##
> ### Data Type ###
> - [Long](types#long)
> ### Description ###
> Gets or sets the order in which each object receives focus when the tab key is pressed. 
> 

## <a id="tabstop"></a>TabStop ##
> ### Data Type ###
> - [Boolean](types#boolean)
> ### Description ###
> Gets or sets the TabStop property, which causes the focus to stop on the control when the tab button is pressed and the object's TabIndex is the next in line. Setting this property to False will cause the object to be skipped when the tab key is pressed to move to the next object.
> 

## <a id="tag"></a>Tag ##
> ### Data Type ###
> - [String](types#string)
> ### Description ###
> Gets or sets the tag property. The tag property can be used to store program specific data. It is not used by twinBASIC and is not visible to the end user.
> 

## <a id="Text"></a>Text ##
> ### Data Type ###
> - [String](types#string)
>
> The Text property 
>
> #### CommandButton ####
> When a ComboBox is set to style vbComboBoxDropdown or vbComboBoxSimple, the Text property gets and sets the text displayed in the textbox portion of the control. When the style is set to vbComboBoxDropdownList, the property is read-only at run-time and will return the text of the selected item.
> #### TextBox ####
> The Text property returns the text in the TextBox. The Text property is limited 20 2048 characters, unless the MultiLine property is set to True, in which case the maximum length is about 32K

## <a id="Value"></a>Value ##
> ### Data Type ###
> - dependent on the control
>
> #### CheckBox ####
> Data Type: [CheckBoxConstants](constants#checkboxconstants)
>
> The Value property of the CheckBox sets and gets the check state of the control, i.e., Unchecked (default), Checked, or Grayed (dimmed).
>
> #### CommandButton ####
> Data Type: [Boolean](types#boolean)
>
> The Value property of the CommandButton control gets and sets the state of the control, i.e., True indicates the button is chosen and False (default) indicates the button is not chosen. **Note**: setting the Value property to True in code will raise the button's Click event.
>
> #### ScrollBar ####
> Data Type: [Long](types#long)
>
> The Value property of the HScrollBar and VScrollBar controls sets the position of the scrollbar. **Note**: Set the Max value to the maximum possible value first, then set the Value property. The scrollbar will display at a point along the bar that represents the percent Value is of Max.
>
> #### OptionButton ####
> Data Type: [Boolean](types#boolean)
>
> The Value property of the Option button gets and sets which option button within a group  is selected. True indicates the button is selected and False indicates the button is not selected.
>

## <a id="tooltiptext"></a>ToolTipText ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="usemaskcolor"></a>UseMaskColor ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="visible"></a>Visible ##
> ### Data Type ###
> - [Boolean](types#boolean)
> ### Description ###
> Gets or sets the visible property. Setting the property to True will make the object appear on the screen. Setting it to false will force it to not be shown.
> 

## <a id="visualstyles"></a>VisualStyles ##
> ### Data Type ###
> - [Double](types#double)
> ### Description ###
> Indicates whether the control will be drawn reflecting the current Windows OS theme.
> 

## <a id="whatsthishelpid"></a>WhatsThisHelpID ##
> ### Data Type ###
> - 
> ### Description ###
> Gets and sets the...
> 

## <a id="wheelscrollevent"></a>WheelScrollEvent ##
> ### Data Type ###
> - [Boolean](types#boolean)
>
> The WheelScrollEvent property determines if the control responds to the mouse-wheel being scrolled. 
>