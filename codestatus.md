# Test results

Test results are compiled on [CDash](https://my.cdash.org/index.php?project=milk-package).

To run test on your system :

	cd _build
	cmake .. -DEXTRAMODULES="milk_module_example"
	make
	sudo make install
	make test

To submit tests to CDash :

	ctest -D Experimental



# Source code status

[![Codacy Badge](https://api.codacy.com/project/badge/Grade/f9c4827075c7447db1880f95e2119353)](https://www.codacy.com/gh/milk-org/milk-package)

| Module  |    status   |  Size  |
|---------|-------------|--------|
| CommandLineInterface | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/9a353bc4127449018e663280295d4016)](https://www.codacy.com/gh/milk-org/CommandLineInterface) | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/CommandLineInterface) |
| ImageStreamIO        | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/dcfd9f03c69341f9bd71a5878c170881)](https://www.codacy.com/gh/milk-org/ImageStreamIO)        | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/ImageStreamIO) |
| COREMOD_arith        | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/3ce1d87bf59e4be58f3093aac9196e97)](https://www.codacy.com/gh/milk-org/COREMOD_arith)        | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/COREMOD_arith) |
| COREMOD_iofits       | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/85e6f65daae345c88a2f24dc7e8bf91a)](https://www.codacy.com/gh/milk-org/COREMOD_iofits)       | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/COREMOD_iofits) |
| COREMOD_memory       | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/80767f11ee1b48d496966e4c3bdd7d53)](https://www.codacy.com/gh/milk-org/COREMOD_memory)       | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/COREMOD_memory) |
| COREMOD_tools        | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/0382441b7f5647c8900628aacba83356)](https://www.codacy.com/gh/milk-org/COREMOD_tools)        |  ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/COREMOD_tools)|
| cudacomp             | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/aa3cfa9fb91e4ba0a530887eb5f845b0)](https://www.codacy.com/gh/milk-org/cudacomp)             | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/cudacomp) |
| fft                  | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/537355d444fb4e6595fb352fb0e14d1b)](https://www.codacy.com/gh/milk-org/fft)                  | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/fft) |
| image_basic          | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/144f08609d5a4e32a5ec4060a2197436)](https://www.codacy.com/gh/milk-org/image_basic)          | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/image_basic) |
| image_filter         | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/5a85401ff3f94c6983bbd0b01dd14cd2)](https://www.codacy.com/gh/milk-org/image_filter)         | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/image_filter) |
| image_format         | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/218632f8ae6c42919c00c410c2582fdb)](https://www.codacy.com/gh/milk-org/image_format)         | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/image_format) |
| image_gen            | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/ff5f469398994615a47c98d15f23652d)](https://www.codacy.com/gh/milk-org/image_gen)            | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/image_gen) |
| img_reduce           | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/9bca8b4a43484077baa5dcdcaa16760b)](https://www.codacy.com/gh/milk-org/img_reduce)           | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/img_reduce) |
| info                 | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/c4af619a4a63406b8bd1cf3b50fddc32)](https://www.codacy.com/gh/milk-org/info)                 | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/info) |
| kdtree               | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/aadc4a20347f4d43b619bfb3a92ceb0f)](https://www.codacy.com/gh/milk-org/kdtree)               | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/kdtree) |
| linARfilterPred      | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/1b0fa47b6ae84336bb46214604ae519d)](https://www.codacy.com/gh/milk-org/linARfilterPred)      | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/linARfilterPred) |
| linopt_imtools       | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/819e6651c443401c9ac1faf05e79faf6)](https://www.codacy.com/gh/milk-org/linopt_imtools)       | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/linopt_imtools) |
| psf                  | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/6484ee6d80a84008a47dc1b2332d3845)](https://www.codacy.com/gh/milk-org/psf)                  | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/linopt_imtools) |
| statistic            | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/2cace1103a57462a8ca6a39741b81062)](https://www.codacy.com/gh/milk-org/statistic)            | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/statistic) |
| ZernikePolyn         | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/5868713ab2154ed38168d9748aca5ec7)](https://www.codacy.com/gh/milk-org/ZernikePolyn)         | ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/milk-org/ZernikePolyn) |

