<h2>Issue with Properties of Sine Program</h2>
<h3>The Signals being Inputted is Reading to be the Same</h3>

https://github.com/user-attachments/assets/29511557-82e6-4954-b2ca-cee5c6acdfe6

<p>This is because the input pins screwed to close to each other leading to interuption for the other things. There was also no AGND connected to AO1 which caused issues to. So It is fixed by connecting the AGND of AO1 to the seperate section AGND in the AI area and also connecting the AO1 pin to any of the pins in the other section of the AI area; in this case we chose AI16.</p>

<p>Another issue that needed to be fixed was the fact that the DAQ Navi was scanning everything for each assistant leading to it picking up the other signals. Therefore, it should scan only a small area for a better reading. The same should be done for the input DAQNavi Assistant.</p>

https://github.com/user-attachments/assets/87c71e55-3af5-4568-8084-545a532ed973

<p>After doing these things, the Reading should be showing to different lines meaning it is fixed as shown below.</p>

https://github.com/user-attachments/assets/2b7c7a68-e649-4ff3-bd7d-e01773eb6037

<h3>How To Make It Read Smoother?</h3>
<p>In order to make it read smoother, you can adjust the sampling rate of the wait(ms) component in the Block Diagram part of the LabVIEW. We found that 200 looks best.</p>

https://github.com/user-attachments/assets/80a5f126-e1b6-4491-9a04-7ba9044bef7a

<p>It cannot be exactly the same due to noise and sampling rate.</p>
