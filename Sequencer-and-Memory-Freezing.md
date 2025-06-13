Accessible in the Tools menu. The task sequencer allows you to run small operations as a larger task. For example, constantly writing the same value/values to an address/addresses

![image](https://github.com/user-attachments/assets/53ab8358-203d-42d6-a65a-e62dd9ec390f)

# Freezing memory
As the image above shows, it's as simple as adding a Set Memory operation at a specific memory address. Change the data type with the drop down to the right of the value field, then enter a new value. The `ByteArray` data type does not allow wildcards.

# Sequences Panel
This contains a list of sequences. The Run Count specified how many times to run the sequence when you click the Start button. The default is once. Typing "inf" or any negative number in it will make it run forever.

Busy Priority is a special option for taking the busy token before starting the sequence, preventing anything else from using it. But by doing this, it stops things like the scanner and the memory viewer's auto refresh from working until the sequence stops. By enabling this without a dedicated connection, you can make the sequence run faster and in real time, whereas otherwise it might have to wait half a second to obtain it from someone else.

Busy Priority is pointless when using a dedicated connection (see below for more info), since busy tokens are only needed for synchronizing the engine's connection.

# Operation list panel
This shows all of the operations the sequence will run. You can add more via the buttons at the top-right.

The Operation Editor Panel shows one or more panels that let you edit the selected operation in the list above that wouldn't necessarily fit in the actual operation row, such as random triggering.

![image](https://github.com/user-attachments/assets/844c36c3-39d5-43d9-8326-f53914e215ef)

Below that is the status bar for the selected sequence. The left side is where you can enable a dedicated connection. By using a dedicated connection, the sequence can freely read/write without worrying about corrupting the main engine's connection. Ideally you'd want to use this for long running sequences like memory freezing

![image](https://github.com/user-attachments/assets/7bd38c86-e0e6-4dd5-9c1c-39f4f08ecb32)

> Note, all sequences not using dedicated connections will be stopped when you change connections (CTRL+O)

The right side just shows the current status of the sequence and the operation currently running.

# Moving things around
You can click and drag the grip icon either on the left side of sequence rows or the right side of operation rows.

# Conditions
Conditions allow a sequence to only run if all conditions are met. For example, say you want to freeze a value but only if another value is within a certain range or equals a certain value (e.g. check boolean is true)

At the bottom of the UI, click Conditions. So far, there's only a memory comparison condition, which you can add by clicking the "Memory Compare" button in the panel header. From there, configure the address to read, the value you want to compare it to, and the compare type. Then, click one of the compare buttons.

> Note, the console value is compared to the specified value. It follows the direction of the operator in the button. So if you select `<`, the condition is met if the value on the console is less than the value you specified.

![image](https://github.com/user-attachments/assets/073fa29a-34dc-4857-b767-ea2c01d920b2)

