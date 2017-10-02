

# Getting started with Xmipp


### Suggested reading

You are invited to read the [[/COSS_20120402_Xmipp3_0.pdf]] presentation to clarify the general concepts about the package.
### Download and Install

Xmipp is now integrated into [Scipion](http://scipion.cnb.csic.es). We recommend that you [install Scipion](https://github.com/biocompwebs/scipion/wiki/How-to-Install) and run Xmipp inside it.

If you need to run old Xmipp, read [[HowToInstall]howToInstallXmipp3.1]].
### Creating the Project

Be sure you have __Xmipp__ properly installed. Go to the desired folder where you want to create your new project and type __xmipp_protocols__. After that, you will be requested to confirm the project creation. Just press __Enter__ and an empty project will be created. The project GUI will appear.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/new_project1.2_anotated.png"/>
### Importing data

Following is an overview of importing and preprocessing data before continue with 2D and 3D steps.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/protocols_start.png"/>
### Project GUI

After some working, you will find your project populated with several __runs__ of different __protocols__. You can find more information about project and protocols gui in the topic [[DevelopingProtocols]]. Your project GUI will looks like this:<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/new_project3_anotated.png"/>
### Launching a Protocol

When you select to create some __protocol run__ from the left panel, a protocol GUI will show up. From this GUI you will be able to select the input values to launch the protocol.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/prot1_annotated.png"/>
### Using Wizards

The __wizards__ are simple but useful GUI that will guide you to select some parameters. Following is the wizard that helps on selecting downsampling factor and frequencies cutoff on CTF estimation.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/wiz_annotated.png"/>
### The project Browser

Another useful tool is the __browser__, which is a normal file browser but it recognizes several images formats, stacks, Xmipp's metadatas and other. It also displays a __preview__ of the selected object and can open files with our visualization tools.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/browser_annotated.png"/>
### Xmipp Programs inside the Project

Although protocols are predefined workflows involving several programs and steps, you can use all Xmipp programs inside your Project. When you click on the __Xmipp Programs__ button on the left panel you will search between all programs and launch the desired one. You will get a lauch GUI just like any other protocol and the same trace.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/prot_prog_annotated.png"/>
### Short guide of Programs

You can also use the programs GUI outside the Protocols, using the options __--gui__, other useful option is __--more__ for displaying more information. The examples section shows you most common uses. In the following page you can find the [[ListOfProgramsv3]]. Just to mention some of the them:

*  __General__
  *  [[Apropos_v3]] Search the programs help and descriptions using keywords (like linux __apropos__)
  *  [[Browser_v3]] Browse files in a directory
  *  [[Showj_v3]] Tool to visualize metadata, volumes, stack and images.
*  __Image__
  *  [[Image_convert_v3]] Useful program to convert between different formats
  *  [[Image_header_v3]] Import/export and print image headers information
  *  [[Image_operate_v3]] A simple images calculator, binary and unary operations
  *  [[Image_statistics_v3]] Min, max, average and standard deviation of images/volumes
*  __Metadata__
  *  [[Metadata_import_v3]] Import text files into metadatas
  *  [[Metadata_plot_v3]] Plot some values from metadata
  *  [[Metadata_split_v3]] Split a metadata in several parts
  *  [[Metadata_utilities_v3]] Operate with metadata





*  __Transformations__
  *  [[Transform_add_noise_v3]] Add random noise to the input images
  *  [[Transform_filter_v3]] Apply different type of filters to images or volumes.
  *  [[Transform_geometry_v3]] Apply geometrical transformations to a set of images or volumes
  *  [[Transform_normalize_v3]] Normalize a set of images or volumes


### Visualizing data

Most of the programs information is now stored in __metadatas__, which are text files base on the [[FileFormats]] format. These metadatas can bee seen as __tables__, with colums (or labels) and rows of data. The [[Showj_v3]] program can visualize this data in a nice way.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/showj1.png"/>

Some of the column (paths to images, volumes, stacks) can be __rendered__. Checking the option __Display__ -&gt; __Render labels__ you will see a preview of them in the table view.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/showj2.png"/>

Or even display like a gallery of images. This is the same way that volumes are viewed (gallery of slices) or stacks.<img src="http://xmipp.cnb.uam.es/twiki/pub/Xmipp/GettingStarted/showj3.png"/>

You can find more information about the use of showj in the topic [[UsingShowJ]]


