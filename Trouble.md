
### java.awt.HeadlessException

Some linux distros ship with a "headless" java, which means that only the non-gui parts of java are installed. Most of the tools in the TauP Toolkit should work fine in this situation, but of course the "taup" tool, which is a GUI, will not. Either use the other command line tools, taup_time, taup_pierce, taup_path, etc, or install a full java, such as openjdk. 