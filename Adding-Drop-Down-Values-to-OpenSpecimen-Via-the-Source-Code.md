# Hello and welcome.

I am currently learning and documenting the code as I go. I do not have a home page for this Wiki as it will not be possible for me to document this repo entirely on my own. I will however document the changes I make and the processes by which I do so in order to provide the community with the resources and necessary documentation on how to make these changes on their own.
As a caution, this wiki and the files in this repo will contain much trial and error while I attempt to engineer solutions on my own and document code. Some of these are unavoidable as I will be testing what functions do as I change them in order to properly document how the software functions. 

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
