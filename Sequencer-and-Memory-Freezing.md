Accessible in the Tools menu. The task sequencer allows you to run small operations as a larger task. For example, constantly writing the same value/values to an address/addresses

![image](https://github.com/user-attachments/assets/53ab8358-203d-42d6-a65a-e62dd9ec390f)

> Note, all sequences not using dedicated connections will be stopped when you change connections (CTRL+O)

# Freezing memory
As the image above shows, it's as simple as adding a Set Memory operation at a specific memory address. Change the data type with the drop down to the right of the value field, then enter a new value. The `ByteArray` data type does not allow wildcards.

# Sequences Panel
This contains a list of sequences. The Run Count specified how many times to run the sequence when you click the Start button. The default is once. Typing "inf" or any negative number in it will make it run forever.

Busy Priority is a special option for taking priority over everything else in the application. MemoryEngine360 is a multithreaded program, but connections are not thread safe, so a synchronization mechanism called "Busy Tokens" exists to prevent multiple threads reading/writing and screwing up the connection. When you make a task busy priority, it obtains the busy token and keeps it until the task is stopped, meaning it has no downtime waiting to obtain it when needed, which makes it run faster.

Busy Priority is pointless when using a dedicated connection (see below for more info), since busy tokens are only needed for synchronizing the engine's connection.

# Operation list panel
This shows all of the operations the sequence will run. You can add more via the buttons at the top-right.

The Operation Editor Panel shows one or more panels that let you edit the selected operation in the list above that wouldn't necessarily fit in the actual operation row, such as random triggering.

![image](https://github.com/user-attachments/assets/844c36c3-39d5-43d9-8326-f53914e215ef)

Below that is the status bar for the selected sequence. The left side is where you can enable a dedicated connection. By using a dedicated connection, the sequence can freely read/write without worrying about corrupting the main engine's connection. Ideally you'd want to use this for long running sequences like memory freezing

![image](https://github.com/user-attachments/assets/7bd38c86-e0e6-4dd5-9c1c-39f4f08ecb32)

The right side just shows the current status of the sequence and the operation currently running.

# Moving things around
You can click and drag the grip icon either on the left side of sequence rows or the right side of operation rows.
