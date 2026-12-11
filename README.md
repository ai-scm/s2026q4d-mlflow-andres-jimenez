# s2026q4d-mlflow-andres-jimenez
This repo contains the activity of the MlFlow assignment

## Credits

In the folder `mlflow-tutorial/`, there is the clone of the repository from user mtpatter, which can be accessed through this link: [Repository](https://github.com/mtpatter/mlflow-tutorial). It follows its guide for MLOps, i.e., machine learning ops for its lifecycle.

## Data cycle

In the data cycle, there are three main processes which are as follows:

1. Extract: In this part, the data is taken on its raw version from its origin source.
2. Transform: The data is then transformed, i.e., cleaned duplicates, empty spaces, formating, anonymizing sensible information, etc. It means to leave the data ready to be loaded for its analysis, display or use in ML models.
3. Load: The preprocessed data is then send to its destiny, whether by batches or real-time streaming. 

## Models lifecycle

The model lifecycle have the following phases:

1. Training: The model is choosed previously and uses the splitted section of the data for training to iterate over it with its algorithm. The model will find its relationships from the features and will be prepared to be tested.
2. Validation: The model is evaluated the metrics that apply (e.g., accuracy, f1-score) and according to its performance it can be labeled as a good model or will require re tuning or data changes to upgrade its performance.
3. Register: The model is versioned to keep tracks of its history.
4. Deployment: The model is put on production and ready to be used by its defined clients, whether from the same organization or customers.
5. Inference: The clients interact with the model affronting it to new and real data and it produces its output, as classification or prediction according to its purpose.

## Changes among them

The data cycle is a prerequisite to develop the model lifecycle, as it needs the data ready to be used in the first phase (training). What can be consider "equal" among them, or can be associated, are the **load phase** with the **deployment phase**, leaving them ready to use and perhaps the **training phase** with the **transform phase**, as in the training the model must be tuned beforehand and the transform phase is designed to clean the data.

## MLFlow

The open-source platform MLFlow is pretty useful to help with the streamline and organize the process of developing, tracking, and deploying ml models.

Its got a tool to group models by tags and functionality, a dashboard to visualize the given metrics, register of the models (versioning), and after this process, putting the model on production.