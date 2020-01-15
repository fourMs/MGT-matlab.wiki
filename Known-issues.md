These are some of the known issues. Please help improve the toolbox by adding bugs and feature requests in the [issues](https://github.com/fourMs/MGT-matlab/issues) section. 

## Linux

On Linux (at least Ubuntu), you need to have the latest [installed](https://se.mathworks.com/matlabcentral/answers/265545-using-videoreader-on-mp4-files-on-linux-using-matlab2015a) gstreamer plugins to have Matlab read MP4-files. This can be done with:

    sudo apt install ubuntu-restricted-extras
    sudo apt install gstreamer1.0*
