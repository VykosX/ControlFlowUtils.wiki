**The following should comprise an in-depth explanation of all the nodes currently available in the VykosX-ControlFlowUtils custom node pack for ComfyUI.**
- Last Edited: 2024-09-07 (VykosX)
---

## Cycle

![Cycle](https://github.com/user-attachments/assets/3ed21e41-e401-4995-8845-4d6d53d9e27c)

Begins a Cycle, a kind of Loop that gets iterated each time a prompt is executed. You can use Cycles to send information forwards into subsequent prompts, allowing for workflows that process data in an iterative manner.

Connect the CYCLE Output of this node to a [Cycle Continue](#Cycle Continue)'s CYCLE Input to begin the loop.

The first iteration of the loop is called a 'DRY RUN' and Data, Aux_Data and Index will all be set to None. Additionally the "Reset?" output will
return True so you can test this with an [IF Selector](#IF Selector) node to determine whether you are in the first execution of the loop. You can also trigger a manual reset to the fist 'DRY RUN' iteration by toggling the Manual_Reset Input. Use the 'DRY RUN' to reset any variables or the state of your
workflow whenever a fresh Cycle has started.

Set your Start, End and Step parameters to the values you would like to iterate from, to and by, respectively. If you'd like the loop to return
automatically to the original Start value, enable the Auto_Reset Input, otherwise the cycle will continue to apply Step to Index on each iteration.

Here is what a minimum Cycle looks like. Replace the Null Output with any data of your choice. Refer to the reference of the following nodes for more information on Cycle Continue and Cycle End.

![Minimum Cycle](https://github.com/user-attachments/assets/13702715-2bc0-4c8d-bf82-eba641ebb744)

## Cycle Continue

![Cycle Continue](https://github.com/user-attachments/assets/6b9e8c4a-7f83-4e15-a785-d758ef37fa31)

Continues a Cycle, a kind of Loop that gets iterated each time a prompt is executed. You can use Cycles to send information forwards into subsequent
prompts, allowing for workflows that process data in an iterative manner.

Connect the Data and Aux_Data outputs of this node to a [Cycle End](#Cycle End)'s Data and Aux_Data inputs to continue the loop, ideally after processing them.

The Index output specifies the current value of the loop counter before Step is applied.

You can connect any outputs to this node's Data or Aux_Data inputs to propagate that data into subsequent prompt executions. This allows you to process data iteratively by queuing multiple prompts at a time or even setting the execution to Instant which will queue up prompts automatically.

Execution can then be interrupted via the [HaltExecution](#Halt Execution) node on demand once your Cycle has finished or for any other reason you may have.

## Cycle End

![Cycle End](https://github.com/user-attachments/assets/ee961a96-8080-42c0-a04a-668ee703dc17)

Ends a Cycle, a kind of Loop that gets iterated each time a prompt is executed. You can use Cycles to send information forwards into subsequent
prompts, allowing for workflows that process data in an iterative manner.

Connect the CYCLE input of this node to a [Cycle](#Cycle)'s CYCLE output node to establish a loop. Information from Data and Aux_Data will flow through
the CYCLE line and be cached to be retrieved upon the next loop iteration.

The Index output specifies the current value of the loop counter after Step is applied. The Finished output returns True if the loop counter has reached
or surpassed the value specified by End.

## UniversalSwitch

Allows you to pick a specific Input or Output to control the flow of execution and transmit data variably based on your selections.

Selection_In determines what Input slot will be transmited and Selection_Out specifies what slot that data will be output to. All other Outputs from this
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
