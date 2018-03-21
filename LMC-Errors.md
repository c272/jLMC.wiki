In the LMC interpreter, there are several error codes that are largely unexplained to the end user. This page is an extended description of these errors, and how to solve problems you may be having with them. If you're looking for errors upon compiling an Assembly script, please refer to the "LMSC Errors" page, found [here.](unfinished)

### EO0 - "Usage is lmc.js ____.LMS".
If you receive this error, you've likely configured your command line parameters incorrectly. This can be caused by:
- Having the input ".lms" file as the wrong argument. (Needs to be ARG1)
- Not providing an input argument (x.lms)
- Not having the specified file in your current directory/invalid filepath.
When attempting to correct these, if all attempts fail, then you can modify the "lmc.js" file in the uncompiled source version to have line 16 as:

`if (false) {`

and then change the variable `filename` to the location of your file.
If this still has no solution, feel free to contact me at @c272, or create a GitHub issue with a full dump of your file and command directory.

### EO1 - "Invalid file extension '____'".
The LittleManComputer.js interpreter only takes Assembly files compiled in the included LittleManScript Compiler (Included in source as compiler.js, or lmsc.js in newer versions). If your file was compiled with an older version of LMSC, or was not compiled at all, your file might not be compatible with jLMC and will need to be recompiled using that version's compiler. This can be done by providing the LMSC with a command line argument to a .txt file containing your Assembly script:

`node lmsc.js script.txt`

If you are still having issues after this, here is a list of problems that can lead to this error:
- Invalid file headers in the .LMS file (Recompile)
- Changing the file extension of the .LMS file
- Using a raw .TXT Assembly script
- Providing a file with more than one full stop in the name ("file.file.lms")

If this still has no solution, feel free to contact me at @c272, or create a GitHub issue with a full dump of your file and command directory.

### EO2 - Spontaneous Program Exit
This will not be provided as a code in the program, rather just an instant crash of the console window. If you're having this error, there could be a few root causes of the problem, namely:
- Not providing `node` as an argument in the uncompiled version (`script.js` instead of `node script.js`)
- Having a version of NodeJS below 6.0
- Your NodeJS installation being corrupt/incomplete/missing "fs"

Attempting to use "`node lmc.js ___.lms`" may fix the error, however this is extremely difficult to solve.
If this still has no solution, feel free to contact me at @c272, or create a GitHub issue with a full dump of your file and command directory.

### EO3 - "Invalid address at line __".
If you've manually edited a compiled LMSC file, then this is likely a result of that.