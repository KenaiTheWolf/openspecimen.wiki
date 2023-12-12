### Modification of the drop down values

Drop down values are currently stored in $project_root/WEB-INF/resources/db/2.0/permissible-values/
In this directory you will find many CSV files utilized by the project to control which values are allowed in the drop down spaces.
1. Modify the csv files to add the sample types you wish to add, ensuring that the format of the CSV including the values in.
2. Checksum the files after you save your modifications. (You'll need to know the author in your development environment and this checksum for the next step)
3. Change directories to $project_root/WEB-INF/resources/db/2.0/
4. Locate permissible-values.xml
5. Add the `runOnChange ="true"` to the changeSet tag for the files you have modified if you have not yet done so.
6. run `gradle cleanbuild`
- This is what I've done so far... so might change.
