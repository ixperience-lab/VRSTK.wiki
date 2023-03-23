# In-VR-Qeustionnaire
To use this toolkit with VRSTK functions, the VRSTK-Questionnaire-Unity package must be installed. This installs a sample scene and some scripts that are necessary for using the toolkit. After the installation of the Unity package, the installation of the VRQuestionnaireToolkit follows. After that, a few steps are necessary to equip it with the VRSTK feature set. These are discussed in more detail in the following subchapters.

## VRSTK-Questionnaire-Unity package installation
The package must be downloaded from the [Github](https://github.com/ixperience-lab/VRSTK/releases/tag/v1.0.0) page and unpacked. Then the "VRQuestionnaireToolkit.unitypackage" can be installed in Unity under "Asset/Import Packages/Custom Packages", this Unity package is located in the unpacked directory under "Extensions". When importing the package, please provide "always import All" to avoid possible conflicts.

## VRQuestionnaireToolkit package installation
After installing the VRSTK questionnaire package, the original [VRQuestionnaireToolkit](https://github.com/MartinFk/VRQuestionnaireToolkit/releases/tag/v1.4.1) must be installed. For this purpose, the package must be installed via the Unity custom package interface as mentioned in the previous chapter.

After the installation of the VRQuestionnaireToolkit, some important steps are necessary so that the functionalities of the VRSTK can be used with the toolkit: 

- removing the content of the Prefab-Folder (.Assets/Questionnaires/Prefab/*)
- remove the content of the Scripts-Folder (.Assets/Questionnaires/Scripts/*)
- unzip the Questionnaires.zip file into current folder (.Assets/Questionnaires/*)

Finally, the examples installed with the VRSTK questionnaire package can be used.

## Uncanny Valley Questionnaire
With the installation of the VRSTK questionnaire package, the questionnaire pool of the VRQuestionnaireToolkit gets extended. A questionnaire called Uncanny Valley Questionnaire is used to evaluate 3D avatars in terms of their human likeability.

### Attention:
This version of the Uncanny Valley Questionnaire is only available in German!

## Simulator Sickness Questionnaire (SSQ)
Regard to the Uncanny Valley Questionnaire, a translation into an existing questionnaire (Simulator Sickness Questionnaire) was also carried out. This adds another questionnaire to the VRQuestionnaireToolkit. 

<!--- ## Validity score --->