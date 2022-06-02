
# Use cases

## 1. Model retraining based on users categorization result 

_Remark:_User categorization - category per picture that was received from user by:
    * user manual categarization (as it is working currently)
    * user responses to model prediction ("Confirm", "Propose different")

**prediction API** - an entry point for model refreshment. It is assumed that model refreshment will happen each time after certain interval. Ajapaik-web will have configuration for a Job/Task which will call prediction API for model refreshment.

**prediction model** - core logic, where model will be retrained after data quality on newly categorized pictures are performed.

**data quality engine** - logic for filtering the data among the users who have categorized it. The main idea for the engine is to exclude those pictures that are not reliable (have debatable/contradictory tags or tagged by users who were providing misleading data). Engine will fetch new records from **users_predictions**, analize these and use for model retraining. 

![Diagram 1_ model refreshment drawio](https://user-images.githubusercontent.com/36757639/171697415-dc2a779b-355d-4348-a93d-6c20d50e1708.png)


## 2. Model category prediction per each picture

**prediction API** - an entry point for picture category prediction. For each provided picture, model will return predicted category.

**prediction model** - core logic, where model will predict a category for a picture provided.

![Diagram 2_ model prediction per picture drawio](https://user-images.githubusercontent.com/36757639/171698963-74fff8bf-a8e0-42bc-8d03-e07e7e828e41.png)

## 3. Model category prediction per each picture (filtering view)

TODO:
1. Think about how efficient could prediction be done?

Some thoughts:
* Maybe it would make sense to run prediction algorithm right after model retraining for all pictures present in ajapaik storage.
* The results could be saved to some storage 
* Each time user would browse the picture (choose specific one or filter pictures by category), the predicted category will be picked from storage
* Before model retraining storage will be "dropped" and recreated again with newly updated data
* That way we could greatly speed up the loading for filtered pictures as we won't execute prediction for each picture present in ajapaik.







