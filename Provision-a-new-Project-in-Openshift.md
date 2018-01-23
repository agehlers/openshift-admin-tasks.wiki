
1) Check if project is already created.

2) If a single env is added get the description, etc with 
```
oc describe project <project>
```
Look for
```
Labels:		category=pathfinder
		environment=prod
		product=<product>
		team=<team>
Annotations:	openshift.io/description=<project description> (<env>)
		openshift.io/display-name=<project display name> (<env>)
```

3) Update project description, etc for an existing project:
```
oc edit project <project>
```

4) Add the project

Checkout openshift-tools project from github

cd into the provisioning/environment folder of the repo
```
run ./create_env -e tools -e dev -e test -e prod
```
provide the following input:

Enter the name of the team: 

* the short team/organization name.  Commonly, this is the ministry name plus program area/branch, but may also be just the program area. (e.g. nrts, moe, tran, agri, jag)

Enter the short name of the product: 

* product acronym/short name (e.g. epic, tfrs, etc.)

Enter the display name of the product:

* product full name (e.g. Transporation Fuels Reporting System)

Enter the description of the product:

* 1 sentence product description

Enter the category of the product:

* pathfinder | venture 

Enter the path to the environment creation template (or enter to skip):

Enter the username name for the user who will be the admin for the new project (or enter to skip):

* GitHub ID of project admin user

Example:
```
./create_env -e tools -e deploy
Enter the name of the team: ag
Enter the short name of the product: devops-lab 
Enter the display name of the product: AG DevOps LAB
Enter the description of the product: AG DevOps LAB
Enter the category of the product: pathfinder
Enter the path to the environment creation template (or enter to skip):
Enter the username name for the user who will be the admin for the new project (or enter to skip): rloisell
```
Creates the following openshift projects:
```
   ag-devops-lab-deploy - AG DevOps LAB (deploy)
   ag-devops-lab-tools - AG DevOps LAB (tools)
```