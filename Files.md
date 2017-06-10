OpenANN Files
==========

Licensing
---------

This source code for OpenANN has been released by BAI (http://www.baxterai.com) under the GNU Affero General Public License v3. The use of intermediary programs or interfaces including file i/o is considered remote network interaction. This does not imply such arrangements do not constitute derivative works.

See the [[License]] wiki page for further information on OpenANN licensing including the Contributor License Agreement.


Dependencies
---------

OpenANN requires a number of dependencies, and their installation instructions are provided on the [[Dependencies]] wiki page. Optional dependencies for OpenANN are listed below;

**Visualisation dependencies** (i.e for OpenGL / vector graphics rendering) can be found here;

* [OpenANNvisualisationDependencies.zip](https://sourceforge.net/projects/openann/files/dependencies/OpenANNvisualisationDependencies.zip) - OpenANN visualisation dependencies

Visualisation dependency files should be placed in the OpenANN output folder, and referenced via the parameter -outputfolder (def: same as OpenANN exe folder). For example, "/home/systemusername/source/temp").


Source
---------
Source includes Linux makefiles, but for Windows compilation, see 'Microsoft Visual C++ Project Files' below.

* [https://github.com/baxterai/OpenANN](https://github.com/baxterai/OpenANN)
* [LICENSE.txt](https://github.com/baxterai/openANN/tree/master/ANN/LICENSE.txt) - GNU Affero General Public License (version 3)


Microsoft Visual C++ Project Files
---------
Project files do not include source (which should be downloaded separately and extracted side by side with the project). Binaries require ANNrules.xml from the corresponding source release to be placed in the input folder (e.g. folder containing OpenANN.exe).

* [OpenANN-19May2017-VC++2010Project.zip](https://sourceforge.net/projects/openann/files/IDE/OpenANN-19May2017-VC++2010Project.zip) - OpenANN VC++ 2010 Project (19 May 2017)
* [OpenANNwithRT-19May2017-VC++2010Project.zip](https://sourceforge.net/projects/openann/files/IDE/OpenANNwithRT-19May2017-VC++2010Project.zip) - OpenANNwithRT VC++ 2010 Project (19 May 2017)


Documentation
---------
Source documentation has been automatically generated using OpenCS (Code Structure Viewer), and is also available in HTML/SVG form (http://openann.sourceforge.net/documentation)

* [ANNSoftwareDocumentation-27July2015aDRAFT.pdf](https://sourceforge.net/projects/openann/files/documentation/ANNSoftwareDocumentation-27July2015aDRAFT.pdf) - ANN Software Documentation DRAFT (27 July 2015)


Examples
---------

Examples of Usage for OpenANN can be found on the [[Examples]] wiki page. Example input can be found here;

* [OpenANNexampleInput.zip](https://sourceforge.net/projects/openann/files/examples/OpenANNexampleInput.zip) - OpenANN Examples


