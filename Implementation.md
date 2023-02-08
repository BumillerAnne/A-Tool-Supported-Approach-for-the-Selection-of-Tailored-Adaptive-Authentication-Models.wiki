With the help of Sirius, an Eclipse project, we create a graphical modeling workbench by leveraging the Eclipse Modeling technologies, including EMF and GMF.
Our Benchmark modeling workbench created with Sirius is composed of a set of Eclipse editors (diagrams, tables and trees) which allow the users to create, edit and visualize adaptive authentication models.
Hence, we propose a modeling tool which natively supports the vocabulary to create an adaptive authentication model and a corresponding security politic file according to \cite{bumiller2022context}. Users don't have to learn concepts which are external to the authentication domain. They just have to learn the views provided by the tool and how to navigate between them. 
After having created and visualized the adaptive authentication model and the corresponding security politics, we extract JSON files containing this information. 

With the help of Jupyter Labs, we propose an interface allowing the user to evaluate the created models on different user paths.
The user has an interface with select widgets to select the model to be evaluated, a user path and the security politics file.
We propose five buttons to evaluate the usability, security, deployability and the privacy for a complete selection (AA model, user path, security politics). 

For each of this criteria, we implement some evaluation metrics, such as a method which counts each criterion's desired properties in the path and computes the authentication path's mean, maximum and minimum values.
The users of our approach can also customize the evaluation metrics. They have access to the working directory where they can customize some evaluation metrics according to our specification in python code.  
The results of the evaluations are stored in a folder. After having all models evaluated, the user can access the results folder to compare the model performance according to all the evaluation metrics. For this step, we also provide some graphical support for the comparison. 
