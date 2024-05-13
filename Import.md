all of the migration scripts are implemented as management commands.

first do the main import of entities, urls, collections, ...
```
./manage.py import
```
the reset the sequence for `apis_metainfo.rootobject`

```
./manage.py sqlsequencereset apis_metainfo | ./manage.py dbshell
```
the next step is to do the relation import
```
./manage.py 02_import_relations
```

```
./manage.py 03_import_annotations --file data/annotations_oebl_export_10-2023.csv
```
