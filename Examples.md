OpenANN Usage Instructions
=================================

* Install all necessary [[Dependencies]] for OpenANN
* Download and extract the OpenANN binary for your platform (Linux / Windows) (or alternatively, download the OpenANN source and compile your own executable)
* Place all ASCII files from the OpenANN "visualisation dependencies" folder (including the OpenANN rules.xml file if existent) in your working folder (e.g. folder containing OpenANN.exe)
* Execute the program based upon the command line requirements

OpenANN Usage Example(s)
=================================

The OpenANN "examples" archive contains prominent examples of OpenANN usage (along with respective input files);

* [OpenANNexampleInput.zip](https://sourceforge.net/projects/openann/files/examples/OpenANNexampleInput.zip) - OpenANN Examples

e.g.

	./OpenANNwithRT.exe -idata new-thyroid.data -oxml neuralNet.xml -oldr neuralNetWithoutSprites.ldr -oldr2 neuralNetWithSprites.ldr -oppm neuralNet.ppm
	./OpenANNwithRT.exe -idata new-thyroid.data -oall neuralNet
	./OpenANNwithRT.exe -ixml neuralNet.xml -oall neuralNet
	./OpenANNwithRT.exe -idata new-thyroid.data -layers 5 -ineurons 5 -oneurons 3 -divtype 2 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 10 oneurons 5 -oall neuralNet -notshow
	./OpenANNwithRT.exe -layers 5 -ineurons 10 oneurons 5 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 10 -oneurons 5 -divtype 1 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 10 -oneurons 5 -divtype 2 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 10 -oneurons 5 -divtype 3 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 10 -oneurons 5 -divtype 4 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 16 -oneurons 4 -divtype 6 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 5 -oneurons 3 -divtype 1 -usesubnets -numsubnets 2 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 5 -oneurons 3 -divtype 1 -usesubnets -numsubnets 3 -oall neuralNet
	./OpenANNwithRT.exe -layers 5 -ineurons 8 -oneurons 4 -divtype 1 -usesubnets -numsubnets 2 -oall neuralNet
	./OpenANNwithRT.exe -layers 4 -ineurons 8 oneurons 4 -oall neuralNet
	./OpenANNwithRT.exe -ui


OpenANN Formal Usage 
=================================

	Usage:  OpenANN.exe [options]

	where options are any of the following

	-idata [string]   : neural network experience data set file

	-layers [int]     : neural network formation number of top level layers (def: 3)
	-ineurons [int]   : neural network number of input neurons (def: dataset dependant)
	-oneurons [int]   : neural network number of output neurons (def: dataset dependant)

	-divtype [int]    : subnet divergence type (1: linear converging, 2: linear diverging then converging, 3: nonlinear diverging then converging, 4: linear diverging, 5: diverging square 2D, 6: diverging square 2D radial bias) (def: 1)
	-divfactor [float]: subnet divergence factor (def: 1.5)
	-con [float]      : probability of a neuron having connection to a previous layer neuron (def: 1.0)
	-conall [float]   : probability of a neuron having direct link with all previous layers neurons (def: 0.0)

	-usesubnets       : create subnets (def: no)
	-numsubnets[int]  : maximum number of subnet layers to create (def: 2)
	-probsubnet[float]: the probability of subnet creation (def: 0.6)
	-subnetdepl       : use subnet dependant number of layers (def: no)

	-epochs [float]   : preset number of training epochs (def: auto)
	-maxepochs [int]  : maximum number of training epochs (def: 500)
	-maxFolds [int]   : number of training folds (def: 10)

	-train [int]      : train neural network (1: yes, 0: no) (def: 1)

	-ixml [string]    : neural network definition .xml input filename (def: neuralNet.xml)

	-oxml [string]    : neural network definition .xml output filename (def: neuralNet.xml)
	-oldr [string]    : neural network display .ldr output filename (def: neuralNetWithoutSprites.ldr)
	-oldr2 [string]   : neural network display .ldr output filename with sprites (def: neuralNetWithSprites.ldr)
	-osvg [string]    : neural network display .svg output filename (def: neuralNet.svg)
	-oppm [string]    : neural network display .ppm opengl output filename (def: neuralNet.ppm)
	-oppm2 [string]   : neural network display .ppm raytraced output filename (def: neuralNetRaytraced.ppm)
	-oall [string]    : neural network display .xml/.svg/.ldr/.ppm default generic output filename (def: neuralNet)
	-notshow          : do not display output in opengl
	-width [int]      : raster graphics width in pixels (def: 640)
	-height [int]     : raster graphics height in pixels (def: 480)

	-inputfolder [string]   : working directory name for input files (def: same as exe)
	-exefolder [string]     : exe directory name for executables; OpenANN.exe (def: same as exe)
	-outputfolder [string]  : temp directory name for temporary and output files (def: same as exe)

	-ui               : loads text user interface upon execution (def: no)
	-version          : print version

	The program performs neural network operations - can load an experience dataset,
	load a neural network definition xml file, form, train, test, and output neural networks
	as .xml and .ldr 

