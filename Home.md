Welcome to the Antenna-MEEP-project wiki!

# Configs
The parameters for a run all live in "config" files. You can view these in the "configs" folder.

<img width="240" height="135" alt="image" src="https://github.com/user-attachments/assets/903838f6-b66f-4451-8b31-17a17ea1a825" />
<br>
<br>

The purpose of these configs is so that it is straightforward to have multiple combinations of parameters saved. 

For instance, lets say I frequently run a 3D 5-horn radiation pattern analysis. I also frequently run a 2D 1-horn radiation pattern analysis. Instead of needing to remember all of the different parameters for both analyses and having to retype them in every time I'm changing back and forth, I create two configs, ex: ANALYSIS_CONFIG_5HORN_3D and ANALYSIS_CONFIG_1HORN_2D. 

<img width="459" height="345" alt="image" src="https://github.com/user-attachments/assets/8b006ff2-2fa7-46fd-9cae-239cc05bd5c2" /><br>*Here I have a few different configs for some different analyses* 
<br>
<br>

Now when I want to run one of those, I can just type in the name of the config and it contains all of the associated parameters. Another bonus is then when you commit the configs to the repository, other people can easily see and use the same parameters you ran.

This is especially helpful because there are many sets of parameters that may be reused across different analyses. For instance, the properties of a GDSII file - such as which layer is which part of the antenna - are likely going to remain unchanged across analyses. Therefore, there is a config for a GDSII file, which then can be reused across analyses.

Now for what all the configs are.
- First there is the GDSIIFileConfigHorn (specifically horn because we will add other antenna types later).
  - These configs live in ~/configs/gdsii_configs.py.
- Next is the AntennaConfig, 
  - These configs live in ~/configs/antenna_configs.py.
  - The property 'gdsii_file_config' should be set equal to a GDSIIFileConfigHorn (or another non-horn type of GDSII file config once we make those)
- Now is the config for the specific analysis type
  - For radiation pattern analysis, there is RadPatternAnalysisConfig.
    - These configs live in ~/configs/rad_pattern_analysis.py. 
  - For VSWR analysis, there is VSWRAnalysisConfig.
    - These configs live in ~/configs/vswr_analysis.py.
- Lastly, there's the AnalysisConfig
  - These configs live in ~/configs/analysis_configs.py.
  - These are the highest level configs. They are the ones you actually call to run in run_analysis.py.
  - These configs have a property called 'analysis_type_config' which should be set equal to a RadPatternAnalysisConfig or a VSWRAnalysisConfig.

For all configs, add on another if you need something different, or change an existing one if you know the current version is no longer needed (i.e. you are tuning the parameters).