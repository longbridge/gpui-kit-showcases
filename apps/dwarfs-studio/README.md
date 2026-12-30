DwarFS Studio is a Linux desktop app for working with compressed, read-only DwarFS filesystem images. You can pack a project folder into a single file and later browse its contents without mounting the image or extracting everything.

# Find a photo by sight

If you remember a picture but not its filename, open a folder in the gallery. Browse the thumbnails, zoom in to check the details, and select the pictures you want to keep.

![Gallery showing six landscape illustrations inside a DwarFS image](preview0.png)

# Pack a folder and check the result

Choose a source folder and a destination for the new image. Run compression trials on a sample of your files to see how the settings affect size and speed. Studio can check the integrity of the finished image before saving it.

![Creating an image of a handbook with integrity verification enabled](preview1.png)

The space map shows which folders account for the most data. Its rectangles represent file sizes before compression, so you can see how much of a project consists of source files, illustrations, or translations.

![Space map of a handbook with folders ranked by file size](preview2.png)

# Recover an earlier version of a file

Compare a saved image with your working folder or with another image. Studio checks regular files by relative path and SHA-256, then groups the results by what changed and which files appear on only one side. When comparing two images, you can also preview line changes in small UTF-8 text files.

![Comparison of two images showing a changed document and files unique to each version](preview3.png)

Select the files you need in the image and extract them to a new folder. You can review the earlier copies alongside your current work before deciding what to replace.

![Two documents selected for extraction while a third remains unchecked](preview4.png)
