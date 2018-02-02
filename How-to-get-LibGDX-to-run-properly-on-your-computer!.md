If you try to run the project without following these steps, you will run into errors telling you that the project cannot find the assets in the assets folder, although it looks like everything is working fine.

**The LibGDX project lives in the folder called _Server Frontend_**.  When importing click this folder, not the entire project with all of the sub-projects or it won't work.

For some crazy reason, LibGDX doesn't work properly without a bit of tinkering, so here are the steps to get it working in each respective IDE:

# IntelliJ

When you are going to open the project for the first time, import your project at the root, and then click `import from Gradle`.  Then tick the `auto import` box, and click finish.  Then proceed with the following steps.

https://github.com/libgdx/libgdx/wiki/Gradle-and-Intellij-IDEA

# Eclipse

Gradle builds should automatically be imported, unless otherwise shown (I don't use Eclipse so I wouldn't know), and then follow the next steps.

https://stackoverflow.com/questions/22822767/file-not-found-when-running-new-libgdx-project

# Netbeans/Others

While there are ways to properly get it done, Netbeans, and other IDEs don't have the same support as the above two IDEs.  I would recommend getting one of them, I use IntelliJ, but Eclipse is just as good.

Thanks,
- Landon