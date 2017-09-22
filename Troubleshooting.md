# Troubleshooting
This contains the most common mistakes people make. Obviously, not every possible issue can be resolved by this this Guide. So if you can't figure out what is wrong, post an issue to the [P4wnP1 issue page](https://github.com/MaMe82/P4wnP1/issues).
If you want us to help you more efficiently, please post the output of `sudo journalctl -u P4wnP1.service`, `uname -v` and the contents of the setup.cfg as well as an exact description of your problem.
## hid_backdoor and hid_frontdoor are not working!
The most common problem is that you did not use --recursive when cloning.
If you are not sure if you did and already executed install.sh, it is enough to delete the your current copy and clone the repository again with the --recursive flag (and execute install.sh again).
