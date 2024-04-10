all of the migration scripts are implemented as management commands.

the first step is to fetch the relations from the legacy API and write them to a `.json` file, this is done using:
```
./manage.py relations_export_to_json
```

Now do the same with the texts:
```
./manage.py texts_export_to_json
```

the next step is to do the import using
```
./manage.py import
```
please check the code, you might have to pass an argument

Then we import the annotation projects, this is done using
```
./manage import_hl_projects --file data/highlighter_projects_oebl_export_10-2023.csv.csv
```

Then we can import the annotations themselves, this is done using. Before that it might make sense to create useraccounts with the same username as in the legacy instance - the script checks if the user for the annotation exists using the username. If the user does not exist, it does not assign a user to the annotation.
```
./manage.py import_annotations --file data/annotations_oebl_export_10-2023.csv
```
