**The following should comprise an in-depth explanation of all the nodes currently available in the VykosX-ControlFlowUtils custom node pack for ComfyUI.**
- Last Edited: 2024-09-17 (VykosX)
---

## Loop_Open

![Loop Open](https://github.com/user-attachments/assets/34c5b28a-2856-4427-b0d9-4be81b9397e0)

Loops allow you to automate entire sections of your workflow by repeating the nodes connected to the Loop a specific number of times or until a specific condition no longer applies.

To use this node, you must link the Loop Output of the [Loop Open] node to the Loop Input of a [Loop Close] node. If you want to iterate a predefined amount of times (such as when using a For Loop) then set your Start, Step and End parameters accordingly. If you would like the Loop to behave as a While Loop instead, then you may set a Condition which must evaluate to True in order for the loop to execute, and it will continue executing indefinitely until the condition no longer evaluates to True. In order to use the Loop as a pure While Loop, you should set Step to 0. You can also have a combined Loop of both For and While types by having both a Condition and a Step set such that the Loop will continue to execute until the Codition is no longer true OR it fully iterates from Start to End, whichever happens first.

You can set the Data and Aux Data Inputs to any Data you wish to iterate on for each execution of the Loop. The data will be preserved so long as you link the Outputs from [Loop Open] node to the relevant Inputs of the [Loop Close] nodes. The LOOP Input is a dictionary containing information about the Loop. It may be intercepted and accessed via [Data Monitor] nodes to extract information about the current Loop, such as the Index, Start, Step, End, Finished status, Condition, and other useful information.

You can use the Index_Override Input to manually force the loop to skip to a specific index prematurely. If Condition does not evaluate to True for the [Loop Open] node, Execution will be blocked and any nodes following [Loop Open] will not execute.

This node uses the new Execution Inversion mechanics and requires an updated version of ComfyUI. It works by dynamically cloning all the nodes that are connected as children of the [Loop Open] and [Loop Close] nodes, while forwarding the data to the copies on each iteration. This is still a bit of proof of concept, so issues may occur. Please report any bugs on the [Issues](https://github.com/VykosX/ControlFlowUtils/issues) page!

## Loop_Close

![Loop Close](https://github.com/user-attachments/assets/368442b5-5940-4f3a-bd28-0ca7691005ca)

To use this node, you must link the Loop Output of the [Loop Open] node to the Loop Input of a [Loop Close] node. If you wish to iterate a predefined amount of times (such as when using a For Loop) then set your Start, Step and End parameters accordingly. If you would like the Loop to behave as a While Loop instead, then you may set a Condition which must evaluate to True in order for the loop to execute, and it will continue executing indefinitely until the condition no longer evaluates to True. In order to use the Loop as a pure While Loop, you should set Step to 0. You can also have a combined Loop of both For and While types by having both a Condition and a Step set such that the Loop will continue to execute until the Codition is no longer true OR it fully iterates from Start to End, whichever happens first.

You can set the Data and Aux Data Inputs to any Data you wish to iterate on for each execution of the Loop. The data will be preserved so long as you link the Outputs from [Loop Open] node to the relevant Inputs of the [Loop Close] nodes. The LOOP Input is a dictionary containing information about the Loop. It may be intercepted and accessed via [Data Monitor] nodes to extract information about the current Loop, such as the Index, Start, Step, End, Finished status, Condition, and other useful information.

Once the Loop is done executing, the FINISHED? Output will return True. If Condition does not evaluate to True for the [Loop Close] node, the loop will terminate and no further iterations will be processed. The final values of any data that has been processed by the Loop can be accessed via the Data and Aux Data Outputs of this node, provided they have been passed to the relevant Inputs.

## Cycle

![Cycle](https://github.com/user-attachments/assets/3ed21e41-e401-4995-8845-4d6d53d9e27c)

Begins a Cycle, a kind of Loop that gets iterated each time a prompt is executed. You can use Cycles to send information forwards into subsequent prompts, allowing for workflows that process data in an iterative manner.

Connect the CYCLE Output of this node to a [Cycle Continue](#Cycle_Continue)'s CYCLE Input to begin the loop.

The first iteration of the loop is called a 'DRY RUN', Index, Data and all Aux_Data Inputs will be set to None. Additionally the "Reset?" output will
return True so you can test this with an [IF Selector](#IF_Condition_Selector) node to determine whether you are in the first execution of the loop. You can also trigger a manual reset to the fist 'DRY RUN' iteration by toggling the Manual_Reset Input. Use the 'DRY RUN' to reset any variables or the state of your workflow whenever a fresh Cycle has started.

Set your Start, End and Step parameters to the values you would like to iterate from, to and by, respectively. If you'd like the loop to return
automatically to the original Start value, enable the Auto_Reset Input, otherwise the cycle will continue to apply Step to Index on each iteration.

Here is what a minimum Cycle looks like. Replace the Null Output with any data of your choice. Refer to the reference of the following nodes for more information on Cycle Continue and Cycle End.

![Minimum Cycle](https://github.com/user-attachments/assets/13702715-2bc0-4c8d-bf82-eba641ebb744)

## Cycle_Continue

![Cycle Continue](https://github.com/user-attachments/assets/7d3310da-1237-4073-ae0b-b39eff121540)

Continues a Cycle, a kind of Loop that gets iterated each time a prompt is executed. You can use Cycles to send information forwards into subsequent
prompts, allowing for workflows that process data in an iterative manner.

Connect the Data and Aux_Data outputs of this node to a [Cycle End](#Cycle_End)'s Data and Aux_Data inputs to continue the loop, ideally after processing them.

The Index output specifies the current value of the loop counter before Step is applied.

You can connect any outputs to this node's Data or Aux_Data inputs to propagate that data into subsequent prompt executions. This allows you to process data iteratively by queuing multiple prompts at a time or even setting the execution to Instant which will queue up prompts automatically.

Execution can then be interrupted via the [Halt Execution](#Halt_Execution) node on demand once your Cycle has finished or for any other reason you may have.

## Cycle_End

![Cycle End](https://github.com/user-attachments/assets/1f9af804-e9f9-4519-b629-78650581ca92)

Ends a Cycle, a kind of Loop that gets iterated each time a prompt is executed. You can use Cycles to send information forwards into subsequent
prompts, allowing for workflows that process data in an iterative manner.

Connect the CYCLE input of this node to a [Cycle](#Cycle)'s CYCLE output node to establish a loop. Information from Data and Aux_Data will flow through
the CYCLE line and be cached to be retrieved upon the next loop iteration.

The Index output specifies the current value of the loop counter after Step is applied. The Finished output returns True if the loop counter has reached
or surpassed the value specified by End.

## If_(Condition_Selector)

![If Selector](https://github.com/user-attachments/assets/8f993b03-aa9e-41e6-89a5-b9d9d8e5d692) ![If Selector Expanded](https://github.com/user-attachments/assets/f5d64f84-726e-40fd-b0b1-91841eb9a8aa)

Allows you to test for a condition and change the flow of execution on your prompt based on whether the condition evaluates to TRUE or FALSE.

**This node supports Lazy evaluation.** Only the Inputs that are required based on the specified condition will be executed.

A and B are the parameters that will be tested against each other and Condition specifies what kind of comparison will be made between them.  If NOT is enabled then the condition will be reversed after evaluation.

If Require_Inputs is enabled, then you must specify the TRUE_IN and FALSE_IN inputs as their values will be forwarded to the Output based on the results of the evaluation i.e. TRUE_IN will be forwarded if the condition evaluates to TRUE and FALSE_IN will be forwarded if the condition evaluates to FALSE. If Require_Inputs is disabled then TRUE_IN and FALSE_IN can be omitted and the raw Boolean values True and False will be returned based on the result of the comparison.

If Condition is set to CUSTOM, you may further specify a custom expression which will be evaluated. Within this expression you may use the variables A and B to refer to those respective inputs as well as any named global variables from [Memory Storage](#Memory_Storage) nodes. Most valid Python expressions, types and built-in functions are supported in the custom expression. For a full list of supported operations please consult the file _'Helper.py'_ included in this node pack.

## Universal_Switch

![Universal Switch](https://github.com/user-attachments/assets/8cce05a1-4c48-423f-85c9-67c49416963a) 
![Universal Switch Expanded](https://github.com/user-attachments/assets/23f21a6a-90e1-4d77-ae9a-0459f79be79d)

Allows you to pick a specific Input or Output to control the flow of execution and transmit data variably based on your selections.

Selection_In determines what Input slot will be transmitted and Selection_Out specifies what slot that data will be output to. All other Outputs from this
node that are not used will return None. This node supports Lazy evaluation. Only the Inputs that are required based on the selections will be executed.

Depending on the mode this node is set to, different actions will occur:

• SWITCH: Transmits the Input chosen by Selection_In on the Output of Selection_Out.

• CYCLE: Similar to SWITCH but all subsequent Outputs will be matched linearly after the chosen Input, wrapping around until all Inputs are matched.

• PASSTHROUGH: All Inputs will be directly matched to all Outputs (Selection_in and Selection_Out are ignored).

• SORT: All Inputs will be sorted and matched to all Outputs (Selection_in and Selection_Out are ignored).

• REVERSE: All Inputs will be inversely matched to all Outputs (Selection_in and Selection_Out are ignored).

If Selection_In is set to 0 (for Modes that support it), the first Input that isn't None will be selected. Similarly, Selection_Out will pick the first Output slot that has a valid connection.

With Selection_In set to -1, all Inputs will be packed into a List and output through the slot specified by Selection_Out. With Selection_Out set to -1,
the Input chosen by Selection_In will be sent to ALL Outputs simultaneously. A Selection_In of -1 and a Selection_Out of -1 will match ALL Input Nodes and ALL Output nodes respectively. With both values set to -1, this is equivalent to PASSTHROUGH mode.

- Current unimplemented but planned features:
    - With Validate_Typing enabled, the Outputs will automatically match the type of their respective Inputs.
    - In the future this node's inputs and outputs will be made to be dynamic, so that if all 6 of them are exhausted, more input/output pairs will be added to the node automatically.

## Memory_Storage

![Memory Storage](https://github.com/user-attachments/assets/560c0b7e-4d00-4713-bddd-3bef3e9d2023)

This node allows you to set and cache values across multiple executions of your workflow so that you can have persistent data to be manipulated on demand.

To use this node, you must give your variable a UNIQUE and CASE SENSITIVE name by which your data will be referred to elsewhere. This Data may then be accessed in any other nodes from this pack that support the FORMULA output such as the [Data Monitor](#Data_Monitor) and inside Custom Expressions of the [IF Selector](#IF_Condition_Selector) node. Refer to the documentation of those nodes to learn how to access Memory Storages within them.

The Input of this node will set the value of the Memory Storage and additionally forward it as a Passthrough to the node of your choice via its singular Output. If Input is missing, the Node will emit the value associated with the Memory Storage specified by Name.

If Reset is set to true, the Memory Storage associated with this node will be cleared instead. The Output of this node will be NULL regardless of Passthrough. Convert this widget into an input to be able to reset the Memory Storage programmatically based on certain conditions.

If AcceptNulls is enabled, you will be able to manually clear the Storage by sending a None type value through Input such as one obtained from the [Null Output](#Null_Output) node in this pack. If AcceptNulls is disabled, any None type values will be ignored, allowing you to ensure the memory is set only to valid values. This can be useful, for instance, when connecting a [Memory Storage](#Memory_Storage] node to a [Universal Switch](#Universal_Switch) node as it will ignore any invalid outputs that were not selected and retain its previous value instead.

## Halt_Execution

![Halt Execution](https://github.com/user-attachments/assets/abcc6baf-3043-4514-b6df-e325aa8907d5)

Allows you to end the current prompt execution on demand or depending on a given condition.

In order for this node to execute, it must be placed in the middle of an operation, so use the Input and Output channels as a Passthrough for any data you may wish to interrupt from being forwarded. To ensure this node runs at a specific and more predictable order, you may also connect the Output of any node of your choice to the Run_After Input of this node. This node should execute only after the previous node is done executing (lazy execution notwithstanding).

You may convert this node's Disable widget to an Input to make it a Condition that you can trigger with an [IF Selector](#IF_Condition_Selector) Node. If Disable is set to False, the current prompt will be halted prematurely when this node is executed.

Method will determine how the execution will be affected. Cancel Prompt will immediately interrupt execution everywhere when this node runs, whereas Block Execution will allow the execution to continue but will prevent any nodes connected to this one from running subsequently.

The Clear_Queue option will additionally clear your Execution Queue and set your Auto-Queue execution mode to Disabled, allowing you to cancel any pending processes.   

The Alert_On_Trigger toggle will further raise an exception when the node interrupts the flow of execution, ensuring no other cached nodes continue executing after this one, giving you ample time to review your workflow's state after it has been halted.

Run_After is an unused optional parameter made available only to ensure this node executes after the node it is connected to.

## Wait_Delay_Execution

![Wait](https://github.com/user-attachments/assets/fdc9e47f-4fe8-4986-9040-b6c79012b6aa)

This node allows you to wait for a configurable length of time before resuming execution. This can be useful if your workflow relies on concurrent or time-sensitive operations, or if you simply want some time to grab a cup of coffee in between generations.

You can specify the length of time to wait in seconds by changing the value of Delay. To wait for less than one second, simply specify fractional numbers, such as 0.001 to wait for one millisecond.

This node's implementation of a delay is useful but very naive. It simply instructs the process to be suspended for however long you specify. For a more robust implementation that actually uses a timer and polls it periodically, while still allowing you to cancel out of the waiting period and even has a nifty little screensaver, look no further than the [Jovimetrix's - JOV Delay](https://github.com/Amorano/Jovimetrix/wiki/Z.-REFERENCE#-delay) custom node.

## Unload_Models

![Unload Models](https://github.com/user-attachments/assets/e7db07cb-2b63-4300-adc1-ad1e6e1f1334)

This node forcefully unloads all models currently loaded by ComfyUI into VRAM. Typically, ComfyUI's memory management does a very good job at managing VRAM automatically to prevent Out of Memory errors. However, on occasion, it may either fail or start paging models into Shared Memory which leads to very slow generation.

If you are having VRAM issues or your workflow utilizes multiple models that do not all need to be loaded to memory simultaneously, it may be very useful to be able to clear them on demand. Simply insert this node in between other operations in your workflow and all the loaded models will be removed from your VRAM.

There are two models of operation depending on the value of ForceUnload. If Enabled, all models will be unloaded immediately, which may cause issues with the workflow if any pending nodes still require access to the model. If Disabled, Model Unloading will be requested instead and ComfyUI will handle unloading it at its earliest convenience. This is analogous to clicking the Unload Model button directly in ComfyUI itself.

## Garbage_Collector

![Garbage Collector](https://github.com/user-attachments/assets/f4c66f95-b3f2-4ddc-9919-bd9a62163f3f)

This node releases any memory currently used by ComfyUI and the underlying framework that is not expressly necessary. It does so by requesting garbage collection from several different sources, including ComfyUI itself, Torch and Python's Garbage Collector.

Use this node to run workflows that are triggering Out of Memory errors due to RAM exhaustion. It may just be enough to let you run a workflow that would otherwise give you errors and not complete. If your issue stems from a lack of VRAM instead, try this node in conjunction with the [Unload Models](#Unload_Models) node, immediately after it.

The Input and Outputs of this node are a simple passthrough that will forward any data sent through this node, after garbage collection has completed.

IF RAM cleaning is enabled, the node will additionally call WinMemoryCleaner.exe to flush memory from Windows and release unused pages from memory. In order for this functionality to work, WinMemoryCleaner.exe must be downloaded from its respective [Github Repository](https://github.com/IgorMundstein/WinMemoryCleaner) and placed within the root ComfyUI folder.

If Mode is set to Run_Async, WinMemoryCleaner.exe will be executed and the workflow execution will continue automatically. This however requires ComfyUI (or rather Python specifically) to be running with Administrative privileges. Otherwise you can use the 'Wait until Completion' mode which does not require administrative privileges and will block execution for a few seconds and resume when the RAM has been thoroughly cleaned and released.

## Data_Monitor
![Data Monitor](https://github.com/user-attachments/assets/41c7c28c-006a-4dd0-a26f-e14b46093698) ![Data Monitor Expanded](https://github.com/user-attachments/assets/c048c7b5-a9b4-4eb1-9dc9-581c37ea21bf)

This is a Multipurpose Node that allows you to visualize, generate and manipulate Data from and to any other nodes.

If the Passthrough Input is set, this node's text will be updated to a visual representation of the Data coming through the Input, converted to a string.
The Output node will forward Passthrough following any modifications specified by Output_Type. 

If Passthrough is missing, the text manually entered into the node will be processed and converted to Output_Type. If conversion is not possible an error will be raised.

You can use the Aux Inputs to further forward Data to be processed by this node, typically in conjunction with the FORMULA Output_Type and the %aux%,%aux2%,%aux3%,%aux4% and %aux5% variable replacements.

Output_Type can have any of the following values:

• ANY: The Passthrough/Text will be forwarded as is without any modification.

• STRING: The Passthrough/Text will be converted to a String before being forwarded.

• INT: The Passthrough/Text will be converted to an Integer before being forwarded.

• FLOAT: The Passthrough/Text will be converted to a Floating Point Number before being forwarded.

• BOOLEAN: The Passthrough/Text will be converted to a Boolean (True or False) before being forwarded.

• LIST: The Passthrough/Text will be wrapped or converted into a List before being forwarded.

• TUPLE: The Passthrough/Text will be wrapped or converted into a Tuple (a list of constants) before being forwarded.

• DICT: The Passthrough/Text will be converted into a Dictionary before being forwarded. You must specify your expressions in "Key1:Value1,Key2:Value2…" format.

• JSON: The Passthrough/Text will be loaded as a JSON dictionary. It must be valid JSON or the function will fail.

• FORMULA: The Passthrough/Text will be evaluated as Python expression, with full support for most common operators, data types and built-in functions. Internally this is implemented through a restricted subset of the Python language to prevent arbitrary code execution. You can see the full list of support operations and functions in the included 'Helpers.py' file. This output mode allows you to perform complex mathematical and logical operations, including conditionals, loops, lambda functions, list comprehensions, return fully defined arbitrary data types and much, much more.

This node further supports Dynamic Variable Notation which will replace the entries for the following variables:

• %AUX%,%AUX2-5%: Replaces the placeholder %AUX%, %AUX2%,%AUX3%,%AUX4% and %AUX5% with the values of the respective Aux Inputs (Not Case Sensitive).

• %PREV%: Replaces the placeholder %PREV% with the value of the Last Output emitted by this node (Not Case Sensitive).

• %VAR_NAME%: Replaces the placeholder %VAR_NAME% with the value of the Memory Storage associated with that name, e.g. %FileName% (All Memory Storage variables are Case Sensitive).

• %CLEAR%: Completely clears the text and the previous saved value, and returns an empty string (Not Case Sensitive).

• __MEM__STORAGE__GET__: Replaces the placeholder __MEM__STORAGE__GET__ with a dictionary of all currently saved Memory Storage entries and their outputs. You can use this to be able to query and manipulate all saved Memory Storages directly (Case Sensitive).

• __MEM__STORAGE__SET__: Force replaces the internal Memory Storage dictionary with a new dictionary specified by the Aux input, allowing you to overwrite all saved Memory Storages directly. __MEM__STORAGE__SET__ will then be removed from the output after the operation is completed (Case Sensitive).

• __MEM__STORAGE__CLEAR__: Deletes ALL current memory storages from Memory. Equivalent to __MEM__STORAGE__SET__ with an empty dictionary {} in the Auxiliary parameter. Use with caution. (Case Sensitive).

• =>__AUX__DISPLAY__PREFIX__: If this string is found inside the Auxiliary parameter, any text preceding this tag in the Auxiliary parameter will be prepended to the final output of the processing, effectively allowing Aux to be used to display additional information in conjunction with Passthrough.

• __AUX__DISPLAY__SUFFIX__=>: If this string is found inside the Auxiliary parameter, any text following this tag in the Auxiliary parameter will be appended to the final output of the processing, effectively allowing Aux to be used to display additional information in conjunction with Passthrough.

## Folder_Search

![Folder Search](https://github.com/user-attachments/assets/62abfe29-4151-42e6-8c18-6fb724d3b71d)

Scans a specified folder for files matching a specific pattern.

Set Folder_Path to the absolute or relative (to ComfyUI's root folder) path of the directory you wish to scan.

Set Search_Mask to the pattern you wish to match files to. '*' will match all characters, '?' will match a single character and '#' should match a single numeric character.  Characters within [brackets] must all be matched unless the sequence begins with the '[!brackets]' character, which will exclude those characters instead. You can also specify an entire range to search for such as [a-z].

You may select Output_Type to be either the entire list of files that were found matching the pattern, or only the current file, in which case one file will be returned each time this node is executed, until all files have been processed, at which point the node will return an empty string and reset the search query.

If Recursive is set to True, then subfolders within the main specified directory will also be scanned.

If Return_Full_Path is set to True, found files will be returned with their full qualified path, otherwise only the filename and extension will be returned.

You may optionally point Save_Output_To to a file to save the output of this node to a log file of your choice, which you could then process separately.

## String_List_Operations

![StringList Operations](https://github.com/user-attachments/assets/637407c3-c9a5-41d6-9be2-c9de08ba9581) ![StringList Operations Expanded](https://github.com/user-attachments/assets/b8afba17-accc-44a0-abe2-e6dccc1f343d)

This node allows you to perform many different types of String and List manipulations based on the selected Operation and the values of its Input and Auxiliary Inputs. You can chain multiples of this node to perform very complex operations or even process data condtionally with the help of [If Selector](#IF_Condition_Selector) and [Universal Switch](#Universal_Switch) nodes.

For most operations, the Result output will specify either its success or return any relevant indexes. Whereas Output will remain unchanged or will be modified to suit the operation. If Start_From_End is chosen, this will begin the operation from the end of the string instead of the beginning or from the last element of a list rather than the first. For operations that are typically case sensitive, you can force them to ignore case sensitivity by enabling Case_Insensitive.

For most operations, auxiliary values will be required. These may be supplied either through the Aux1 to Aux3 slots which accept arguments of any type, or through the built-in Param1 to Param3 string inputs. The latter will be prioritized for convenience if they are not left empty. For more advanced operations that require parameters that are not strings, please use the Aux Input slots directly.
 
The following operations are available, with their respective required and optional arguments. Optional arguments are denoted within [brackets]:

• COMPARE: Compares the values of a String or List specified by Input to the values specified by any of the Auxiliary inputs. The Result will be a binary sum of how many of the Auxiliary Inputs match Input. For instance, if only Aux1 matches Input, the Result will be 1, If only Aux2 matches Input the result will be 2. If they both match the result will be 3. And if all Aux inputs match the result will be 7. If no matches occur the result will be 0. For strings, the comparison is the same between Input and all Aux Inputs, but for Lists, The elements will be matched in order, such that Aux1 will be compared to Input[0],Aux2 will be compared to Input[1] and Aux3 will be compared to Input[2]. If Start_From_End is enabled, the comparisons will be done in reverse order.

⸨ Input:String/List = Original expression compare, Aux1,[Aux2,Aux3]:String/List = Expressions to compare against. ⸩

• CONCATENATE: Appends one or multiple Strings or Lists to each other. If Start_From_End is enabled, the values will be prepended to the beginning of the Input rather than appended to the end.

⸨ Input:String/List = Expression to append to, [Aux1,Aux2,Aux3:String/List] = Other expressions to append. ⸩

• COUNT: Returns the number of times that a given expression occurs within a source expression. The number of times the substring is found within Input will be returned in Result and Output will be unchanged. Start_From_End has no effect.

⸨ Input: String/List = Expression to process, Aux1:String = Substring to search for. ⸩

• ENDS_WITH: Tests if a given String or List ends with the specified substring. The result of the operation will be returned in Result and Output will be unchanged. Start_From_End will reverse the list or string prior to checking. For Lists only the first or last element will be checked depending on Start_From_End.

⸨ Input:String/List = Expression to process, Aux1:String = Substring to search for. ⸩

• EXTRACT_BETWEEN: Returns a List of extracted substrings found within a source String or List that match a given pattern. You can use this operation to extract values within delimiters of your choice. E.g. "This %is$ a %test$!" will return a List containing ["is","test"]. The delimiters to check for may be the same or different. Output will be the List of substrings found or an empty list if there were no matches. Result will be the number of tokens extracted.

⸨ Input:String/List = Expression to search for tokens to extract. Aux1:String = Preffix Delimiter, [Aux2:String] = Suffix delimiter. If Aux2 is omitted, it will be treated as the same as Aux1. ⸩

• FIND: Attempts to locate a given substring within an Input List or String. If Input is a list, the Result will be a list with the first occurrence of the substring in each element. If the Input is a string, the Result will be an integer with the index of the first ocurrence of the substring. If the substring is not found, this integer will be -1 instead of the index at which the substring occurs. You can further tune the specifics of the operation with the Aux2 and Aux3 optional parameters to restrict matches only to given portion of the Input. Output is not changed by this operation. If Start_From_End is specified, the operation will instead look for the last occurence of the substring.

⸨ Input:String/List = Expression to process, Aux1:String = Substring to find, [Aux2:Int] = Initial Position to search, [Aux3:Int] = Final Position to search. ⸩

• GENERATE: Repeats a given string a specified number times, optionally separated with a delimiter of your choice. Output is a string repeated a given number of times. Result will be the True if operation succeeds and False otherwise.

⸨ Input:String = Base expression to generate, Aux1:Int = Number of times to repeat, Aux2:String = Optional Delimiter that will be inserted for each repetition. ⸩

• GET_LINE: Retrieves a specific line from a String or a specific element from a List. Output will be the line or element chosen, or an empty string if the operation fails. Result will be the True if operation succeeds and False otherwise. If Start_From_End is specified, the expression will be parsed in reverse order.

⸨ Input:String/List = Expression to parse. Aux1:Int = Line Number or Index of a list element to retrieve. ⸩

• IS_ALPHA: Tests whether an expression contains exclusively alphabetical characters. Result will be True if the operation succeed, False otherwise. Output will not be changed.

⸨ Input:String/List = Expression to parse. ⸩

• IS_NUMERIC: Tests whether an expression is numeric and can be successfully typecast to a FLOAT. Result will be True if the operation succeed, False otherwise. Output will not be changed.

⸨ Input:String/List = Expression to parse. ⸩

• JOIN: Joins a List into a String, optionally separated by the delimiter of your choice. Result will be True if the operation succeed, False otherwise. If Start_From_End is set, the list will be joined in reverse order of the elements. Output is a string with the joined elements.

⸨ Input:List = List to join. Aux1:String = Optional delimiter to separate each element⸩

• LENGTH: Returns the length of a string or the number of elements in a List. Result will be set to the length of the expression. Ouput will not be changed. Start_From_End has no effect.

⸨ Input:String/List = Expression to evaluate. ⸩

• LOWERCASE: Converts an expression to lowercase. For lists, all elements will be converted. Result will be True if the operation succeed, False otherwise. Output is a converted expression.

⸨ Input:String/List = Expression to evaluate. ⸩

• PROPERCASE: Converts an expression to Propercase (the first letter of each sentence will be capitalized). For lists, all elements will be converted. Result will be True if the operation succeed, False otherwise. Output is a converted expression.

⸨ Input:String/List = Expression to evaluate. ⸩

• RANDOM_INPUT: Returns one of the inputs (Input,Aux1,Aux2,Aux3) of the node at random. If the Input is missing it will not be considered.

⸨ Input:Any = Input to randomly choose from. [Aux1,Aux2,Aux3:Any] = Optional inputs to randomly choose from. ⸩

• RANDOM_ELEMENT: Returns an element from an Input list at random. If Aux1 is True then the element will be removed from the source list after being returned.

⸨ Input:List = List to choose an element at random from. [Aux1:Boolean] = Whether to pop the item from the list or simply return it. ⸩

• REPLACE: Replaces any occurrences of a given substring within an Input List or String. For Lists, each element will be evaluated separately. Result will be True if the operation succeed, False otherwise. Output will be in the same form as Input, after the replacements have been made.

⸨ Input:String/List = Expression to evaluate. Aux1:String = Substring to search for. Aux2:String = Expression to replace the substring with. [Aux3] = Maximum number of replacements for each element. ⸩

• SLICE: Outputs a subsection of the Input according to the given parameters. Negative values are also possible for the Auxiliary inputs. This uses Python's slice notation, consult the Python slicing documentation if in doubt. Result will be the length of the sliced expression. 

⸨ Input:String/List. [Aux1:Int] = First element/character to slice from. [Aux2:Int] = Final element/character to slice to. [Aux3] = Step to skip for each iteration. ⸩

• SPLIT: Outputs a list from a String divided by the delimiter of your choice. Opposite of Join. Result will be the length of the Output list. 

⸨ Input:String = Expression to split, Aux1:String = Delimiter to split the string by, [Aux2:Int] = Maximum amount of splits before the remainder of the string is returned untouched. ⸩

• SPLIT_LINES: Outputs a List with all the separate lines of a given String. Result will be the length of the Output list. 

⸨ Input:String = Expression to split. ⸩

• STARTS_WITH: Tests if a given string or list starts with the specified substring. The result of the operation will be returned in Result and Output will be unchanged. Start_From_End will reverse the list or string prior to checking. For Lists only the first or last element will be checked depending on Start_From_End.

⸨ Input:String/List = Expression to process, Aux1:String = Substring to search for. ⸩

• STRIP: Removes a given set of characters from the beginning and end of a string. Result will be the length of the new expression after stripping. The output will be the stripped string. Start_From_End has no effect on this operation.

⸨ Input:String = Expression to process, Aux1:String = Characters to remove. ⸩

• TO_LIST: Attempts to convert the Input to a List. If the Input is already a list, no changes are made. Result will be True if the operation succeed, False otherwise. If Start_From_End is set the output will be reversed.

⸨ Input:Any = Expression to convert to List. ⸩

• TO_STRING: Attempts to convert the Input to a string. Raises an error if not successful. Result will be True if the operation succeed, False otherwise. If Start_From_End is set the output will be reversed.

⸨ Input:Any = Expression to convert to String. ⸩

• TRIM_SPACES: Removes spaces from the beginning and end of an expression. Result will be the length of the new expression after trimming. 

⸨ Input:Any = Expression to remove prefix and suffix spaces from. ⸩

• UPPERCASE: Converts an expression to UPPERCASE. For lists, all elements will be converted. Result will be True if the operation succeed, False otherwise. Output is a converted expression.

⸨ Input:String/List = Expression to evaluate. ⸩

## Image_Resolution_Adjust

![Image Resolution Adjust](https://github.com/user-attachments/assets/5146d228-3e44-44e2-9cfb-f0e78d84efc1)

This node receives a given image size Source_Width and Source_Height and performs calculations to automatically resize the image based either on a given Scaling_Factor or towards a specific Target_Width and Target_Height.

If the Scaling Factor is used the image's aspect ratio will be adjusted directly. If the value is > 1, the image's width will be multiplied by the Scaling_Factor. If the value is < 1 the image's height will be changed instead.

If either Target_Width and Target_Height (but not both) are specified, the image final size will be adjusted to be rescaled to the target, while still attempting to maintain the closest possible approximation to the original Aspect Ratio. The aggressiveness of this approximation is determined by the value of Tolerance, which will make sure the final sizes are always multiples of Tolerance. If Both are specified (such that they are the same to each other or identical to the Source values), the Adjusted Width and Height will be returned immediately, as no further calculation is required.

For the most part the default values work well, and you should specify either a Target_Width or Target_Height to obtain the desired effect, although Scaling_Factor can also be useful in certain situations. 

## Fallback_Image_Previewer

![Fallback Image Preview](https://github.com/user-attachments/assets/678b35f9-8c3c-4af3-a062-7b53563f5c2f)

Allows you to preview an image even when the input is invalid or missing. If the input image is missing a black empty image of dimensions defined by Fallback_Width and Fallback_Height will be generated. If either parameter is set to 0 then no placeholder image will be generated.

If the Save_Image toggle is enabled (and there are Input images present) the image will be saved to ComfyUI's output folder, otherwise it will only be displayed. 

## Fallback_Any_Batch

![Fallback Any Batch](https://github.com/user-attachments/assets/8fef5632-7e20-4719-a838-1ae3dd91e21e)

This node allows you to easily create batches from any type of Data. This is invaluable when working with Loops as often you will have different amounts of image generations or data to process depending on the iteration. This node silently ignores any missing inputs allowing you to be conditional with your batches.

Supported Data types are Tensors (images, latents, models, etc), Lists, Tuples and Primitive data types (strings, integers, floats, etc).

When batching images, the final output size will match the dimensions of the very first input image. We recommend creating batches of a single type per node, mixing and matching different types of data into the same batch may have unexpected behavior.

## NOT_(Invert_Condition)

![NOT](https://github.com/user-attachments/assets/56a4229d-f0ea-45a8-a408-6b19fc8853d9)

This node is a simple NOT gate that will invert any conditions that go through it (i.e. conditions evaluating to True will become False and vice versa).

If Mode is set to Logical, instead of performing a Boolean NOT operation a BINARY not will be executed on the value instead. This is meant to be used for numeric values rather than Booleans. For more information on how this works, consult the Wikipedia page on [Two's Complement](https://en.wikipedia.org/wiki/Two%27s_complement).

## Null_Input

![Null Input](https://github.com/user-attachments/assets/4a48687c-c002-4a1e-aebb-a2c11173d9a7)

This node allows you to forward a Null Input (None type) to other nodes, which can sometimes be useful to disregard certain options or to form a connection to a node where you don't actually care about the output.

In the future, the inputs of this node will be made dynamic so only one node is needed for multiple connections.

We recommend keeping this node minified, like this:

![Null Input Minified](https://github.com/user-attachments/assets/0155ecaa-2323-4fd9-a8fa-9a81d42027eb)

## Null_Output

![Null Output](https://github.com/user-attachments/assets/dace95a4-2a12-4c0a-a95b-5bdaac52e29c)

This node allows you to forward a Null Output (None type) to other nodes, which can sometimes be useful to disregard certain options or to form a connection to a node where an input is mandatory but not actually useful, or simply to be able to compare directly against a None type.

We recommend keeping this node minified, like this:

![Null Output Minified](https://github.com/user-attachments/assets/973e8888-1c60-40f3-af5f-af5b583f7726)

## Simple_Toggle

![Simple Toggle](https://github.com/user-attachments/assets/668f0a9d-7ee5-4b65-ac22-8ca03f87d1ed)

This is a simple Toggle node that allows you to quickly emit True or False values as inputs for other nodes. If not regularly changing the output, we recommend keeping the node minified: ![Simple Toggle Minified](https://github.com/user-attachments/assets/2ed67d10-5fb0-43a1-9995-4ce32bd80b8b)

## Read_Text_File

![Read Text File](https://github.com/user-attachments/assets/dbd2d1ab-0555-4ebd-89fd-429cbab9b7bb)

This node receives a file path and reads the contents of the file into a string buffer in the UTF-8 format and returns the data read.

If a given Line number is specified, only that line will be returned. If Line is 0, the entire file will be read as plaintext and returned.

If On_EOF is set to Ignore, Line numbers larger than exist within the file will be silently ignored and the node will return an empty string. Otherwise an error will be raised to alert the user.

## Save_Text_File

![Save Text File](https://github.com/user-attachments/assets/4141782c-f040-41cd-8e3b-c551633177cd)

This node receives a file path and writes the contents of Text to the file in question, in UTF-8 plaintext format. The result of the operation is then returned by the Boolean Output SUCCESS?.

Depending on the writing Mode of your choice, the file may be either Appended to (new lines will be added to the end of the file without changing the original content), Overwritten (the file will be removed and replaced with the contents of Text) or if Mode is set to New Only, the operation will fail if the file already exists and its contents will remain unchanged.

Additionally, if the Mode is set to Append you may choose whether or not to add a New Line terminator at the end of the file, so that any subsequent writes start in a new line rather than being written contiguously.

To specify a dynamic Text, convert the Text widget of this node to an input.

## Model_Selector

![Model Selector](https://github.com/user-attachments/assets/cd20ec99-18fe-4529-9a66-9b096416d26e)

This node allows you to query a list of all the Checkpoint models available to ComfyUI.

You can select a single checkpoint model, ready to be forwarded into the Loader node of your choice. Run_After is an unused optional parameter made available only to ensure this node executes after the node it is connected to.

In the future you will also be able to retrieve a list of all the available results as a multiline string for further processing. Further functionalities are also planned for this node, as well as the LoRA and VAE Selector nodes.

## Lora_Selector

![LoRA Selector](https://github.com/user-attachments/assets/3957afd7-e277-4d17-ac7f-1c5d32c00c78)

This node allows you to query a list of all the LoRA models available to ComfyUI.

You can retrieve a single LoRA, ready to be forwarded into the Loader node of your choice. Run_After is an unused optional parameter made available only to ensure this node executes after the node it is connected to.

## VAE_Selector

![VAE Selector](https://github.com/user-attachments/assets/a95f9358-773e-4581-a870-9f0ec0a9f933)

This node allows you to query a list of all the VAEs available to ComfyUI.

You can retrieve a single VAE, ready to be forwarded into the Loader node of your choice. Run_After is an unused optional parameter made available only to ensure this node executes after the node it is connected to.
