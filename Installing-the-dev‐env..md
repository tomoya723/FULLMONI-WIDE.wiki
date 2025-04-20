## What is the development environment?
![image](https://github.com/user-attachments/assets/91cb3f70-4696-4ecb-8811-c9fd1398a2ef)
![image](https://github.com/user-attachments/assets/ad4a006d-a868-41f5-ac9d-c145d3a816f6)
![image](https://github.com/user-attachments/assets/f6c4b412-9ec0-4ec8-9313-c3d1001c038a)
<br>
This project uses the Renesas RX MCU.<br>
The IDE is Renesas e2studio and the compiler is GCC-RX.<br>
The LCD is driven using QE for Display/emWin,<br>
and the screen design can be freely done using AppWizard.<br>
<br>
## Links
[Renesas e2studio](https://www.renesas.com/ja/software-tool/e-studio?srsltid=AfmBOorsmU64D5qFvDcxwOhzV2m4uL9meJKYd1iqpxThIiSabg37uNHX)<br>
[Renesas RX](https://www.renesas.com/ja/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus?srsltid=AfmBOorfr-hk9cY4muQLhZMQnLPVOjarjW0BqZRlwwi5KvRkIfNNztFH)<br>
[Renesas RX72N](https://www.renesas.com/ja/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx72n-rx-family-flagship-32-bit-microcontroller-highest-performance)<br>
[Renesas QE for Display](https://www.renesas.com/ja/software-tool/qe-display-development-assistance-tool-display-applications?srsltid=AfmBOop8_RXoUXdxGVcInGH9kykT-_rEs79X88S92Pmbx9xkmhtf0PGG#downloads)<br>
[SEGGER emWin](https://www.segger.com/products/user-interface/emwin/)<br>
<br>
## renesas e2stuio download.
https://www.renesas.com/ja/software-tool/e-studio?srsltid=AfmBOopXd3Uk4rsWwI0UJHkKNc-dlK4t37bfmkhZGxnZqnJl6XQhrSaW<br>
Select RX<br>
![image](https://github.com/user-attachments/assets/93340966-6804-45aa-a721-d0559f3d68e6)<br>
Click on the latest installer to download it.<br>
![image](https://github.com/user-attachments/assets/43d5448b-4489-46f6-86a2-7dffb33da6f2)<br>
Register or log in if necessary.<br>
![image](https://github.com/user-attachments/assets/2b621d45-e5b7-44b9-b6ea-3ba9a2d96093)<br>
Once the download starts, grab a schnitzel and a beer.<br>
![image](https://github.com/user-attachments/assets/ef341266-ef75-44c3-8b1f-7eaf68d42ab9)<br>
All you have to do is install it.<br>
![image](https://github.com/user-attachments/assets/5b30e693-ee6e-4ffc-8512-799c391c3c03)<br>
Choose something normal.<br>
![image](https://github.com/user-attachments/assets/a02a6c79-12ab-483b-90ba-86ff2bef8503)<br>
![image](https://github.com/user-attachments/assets/2313a8b5-07aa-4a0a-a6fa-c94bfb488492)<br>
Select RX, which is the FULLMONIWIDE MCU.<br>
![image](https://github.com/user-attachments/assets/645d3c86-0140-4cc9-bf72-e3c277c80a9a)<br>
In addition to the base selection, add "QE for Display".<br>
FULLMONI_WIDE uses this middleware to implement its functions.<br>
![image](https://github.com/user-attachments/assets/fe72c66d-a35e-455d-9389-2fa3ece08ad8)<br>
Then just click appropriately and you're done.<br>
## Initial settings.
Specify the workspace location.<br>
However, this does not matter as you will specify the GIT clone later.<br>
![image](https://github.com/user-attachments/assets/66ba9eca-6630-48eb-afd6-1b0730a49800)<br>
Open the Git perspective.<br>
![image](https://github.com/user-attachments/assets/1518335b-edf2-4767-81f9-772101720aa5)<br>
![image](https://github.com/user-attachments/assets/a3e4baec-2a39-4fee-b390-56bd6acdb96a)<br>
Select "Clone a Git repository"<br>
![image](https://github.com/user-attachments/assets/ce432f91-3e54-40ac-9298-746afaa039dc)<br>
Specify "https://github.com/tomoya723/FULLMONI-WIDE" as the source.<br>
![image](https://github.com/user-attachments/assets/d5fb97cb-0341-455c-bb06-bf783a711522)<br>
Select the branch you need (usually all is fine).<br>
![image](https://github.com/user-attachments/assets/8f40c090-eec6-4080-abca-643dc473bde2)<br>
Specify the path to create the Git clone and finish.<br>
![image](https://github.com/user-attachments/assets/dfc3a86a-80f0-40a4-bbfc-84d01c0e3ed4)<br>
Let's have a beer here too.<br>
![image](https://github.com/user-attachments/assets/d8d811df-d990-435e-961f-75f0593b1d70)<br>
After a while the clone will be completed.<br>
![image](https://github.com/user-attachments/assets/862db21c-3a27-410c-bdc2-1fdaa362265f)<br>
## import into project.
From the Project Explorer, select Import Project.<br>
Select Git → Projects from Git (with smart import)<br>
![image](https://github.com/user-attachments/assets/be82e699-0718-4f4b-9c8d-65e66969497d)<br>
Select "Existing local repository".<br>
![image](https://github.com/user-attachments/assets/d1aa851e-c1a6-4ffe-b2bc-6903502bdb7e)<br>
Select the cloned project.<br>
![image](https://github.com/user-attachments/assets/7b31f595-44be-41bc-b1e2-dc7f85709298)<br>
Select only "Firmware" and click Finish to finish.<br>
![image](https://github.com/user-attachments/assets/0976f435-8894-49dd-8991-cd5b3bfc0629)<br>
## Toolchain specification.
Since no toolchain is set by default, select GCC for Renesas RX.<br>
![image](https://github.com/user-attachments/assets/d5d804b8-a4e1-4e00-a3fa-b82e5a9ef767)<br>
## AppWizard Install.
Run the installer in the "tool" folder in the "r_emwin_rx" generated by the Smart Configurator.<br>
![image](https://github.com/user-attachments/assets/3323c5ea-e32d-4268-a817-47357bd4562b)<br>
![image](https://github.com/user-attachments/assets/f836ea4e-5ca1-4c1f-b2da-3e14f6827cbe)<br>
Click OK a few times and you're done.<br>
Associate the "*.AppWizard" launch with the AppWizard.<br>
![image](https://github.com/user-attachments/assets/97fcadec-7514-44e2-b6d8-d49f5bf3151a)<br>
Now, by double-clicking on the image resource file in the Project Explorer, the GUI editor will be launched.<br>
![image](https://github.com/user-attachments/assets/e1219846-f96c-4fe2-b4b7-1fe221f47852)<br>
![image](https://github.com/user-attachments/assets/9178d076-255c-4096-8b8f-46e0d41ca522)<br>

