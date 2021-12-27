While the engine's build system is almost ready to run from Rider there are still a couple of kinks to iron out before we're there, in the mean time here's a short tutorial to help users of this IDE out.

- Follow the instructions listed in the readme under [Build Stride without Visual Studio](https://github.com/stride3d/stride#build-stride-without-visual-studio)
- The editor should be built now, make sure that's the case by navigating to ``stride\sources\editor\Stride.GameStudio\bin\...`` and find the executable inside one of those sub-directories.
- Open Stride.sln with Rider.
- Make sure that the project configuration is setup properly:

![image](https://user-images.githubusercontent.com/5742236/147459445-d8f88d75-22cd-47ad-adcd-aab309752d1a.png)

- Edit the **GameStudio** configuration

![image](https://user-images.githubusercontent.com/5742236/147459600-3a10c322-45b6-4aec-986f-c8ae5d832c04.png)

- Remove the pre-launch build job and apply

![image](https://user-images.githubusercontent.com/5742236/147459702-1daf074e-2441-4d77-afa2-7ebb1974dc11.png)



You can now press the debugger button whenever you need to start a debugging session, and compile from the command line between each major changes.

![image](https://user-images.githubusercontent.com/5742236/147461491-1868f285-8e15-4a9c-84fb-e4c24f5ab723.png)



To hotreload your changes you either have to pause and continue the program or press on the hotreload button at the top of the text editor when/if it shows up.

![image](https://user-images.githubusercontent.com/5742236/147461531-05af59f7-fedf-44a2-b4ee-d1aa25502210.png)