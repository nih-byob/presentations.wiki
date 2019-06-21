# NIH Bring Your Own Bioinformatics Discussion Notes

Here, some brief meeting minutes / notes related to discussions that take place BYOB meetings will be recorded.

## June 20, 2019 (Singularity for Reproducible Research)

**What are the main practical differences between containers and virtual machines?**

- Virtualbox, etc. use all of the resources allocated to them vs. containers which can
  dynamically utilize resources.
- Containers tend to be more portable (lightweight file definitions, SingularityHub, DockerHub, etc.)
- More information: https://www.bmc.com/blogs/containers-vs-virtual-machines/

**Can you talk a little more about how you add environmental variables to your file? Many people aren't really conscious of what runs "in the background Is there an automated way for a non-expert user to detect all the relevant variables they need to specify?**

> Honestly, the most frustrating and time consuming part of creating my container was finding out how to set all the environmental variables and get dependencies. I am not an expert in this either by any means but the purpose of adding paths to the $PATH variable is to provide the shell with the location of the application’s executable file in the system. This makes it so you don’t have to provide the full path of the tool you want to run and instead specify a simple name. If you see my recipe file, the path that you have to add to the $PATH variable is usually the path where we did ‘make install’ in. But a lot of tools like java for example depend on other environmental variables being set to function properly so the hope is that these tools have good documentation on what variables to set and how. I depended a lot on google and stack overflow.

> Some package installers like apt and Conda might do this for you so if you really don’t want to get into setting environmental variables I would try to install it with one of these. The other way you can go is to see if you can download a prebuilt container of your tool from docker or singularity hub.

**Is the main point that makes Singularity different from other containers the compatibility with HPC?**

> Yes, it seems that Singularity fills a niche in that its main advantage is being able to run containers on HPC.

**Are there other differences with common container options?**

> From what I’ve learned, the main differences that set Singularity apart from software like Docker is it’s security model. Even though Docker is the most used container software, security concerns prevent it from being used on HPCs.

> There are other differences in terms of the make up of the containers themselves but this is above my technical understanding.

> If you weren’t interested in running your containers on HPCs, Docker could be a great option for your container needs as well. If you do go with docker and decide you want to run your container with Singularity later on, you can always build a singularity container from the docker container and then scp the Singularity image file to a HPC of your choice.