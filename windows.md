# Using Logs to Help You Track Down an Issue in Windows

<b>Introduction</b>

In this lab, you'll use logs to help you troubleshoot and track down an issue. As an IT Support Specialist, it's crucial that you know how to troubleshoot and "follow the cookie crumbs." There are five different issues that you'll need to resolve, using the skills you've learned so far in this course.


<b>What you'll do</b>

Here are the concepts you need to be familiar with before taking this lab:

- Updating software that's out-of-date

- Finding and deleting files

- Modifying file permissions

- Finding and terminating specific processes

<b>The scenario</b>

Your computer is having some issues and you can't seem to figure out what's wrong. Argh! Dig through the logs to figure out how to fix these issues.

You'll use logs to identify issues on a Windows VM, which you'll then fix using the knowledge you've gained from the other labs that you've completed.


## Viewing logs on Windows

To view logs on Windows, you should use the Event Viewer application. To open Event Viewer, open the Start menu and search for "event viewer". The application icon should look like the image below. Click it to open the application.

![alt text](image.png)

Once open, it should look like this:

![alt text](image-1.png)

Feel free to resize the window at any time, to make the text easier to read. Next, click on the "Windows Logs" folder in the far-left column. Then, select "Application" to view the application logs, where the logs for this lab are located:

![alt text](image-2.png)


Scroll through the logs to find the five logs that you need to fix for this lab. They should have a time that's close to when you started the lab, and the "Source" field should be "Qwiklab". To view details of a log entry, click on it in Event Viewer, and a message window will open at the bottom of the Event Viewer window.

We'll walk through one of the logs, then the other four will be up to you. You're on your own...but you've got this!

### Low disk space!

Find and click on the log with "Qwiklab" as the source and Event ID 5:


![alt text](image-3.png)

This log is warning you about a large file that's taking up disk space, but it doesn't specify the file name. On Windows, you can find large files using the File Explorer.

![alt text](image-4.png)

Open it and navigate to your C:\ directory, then click the search bar at the top right. A "Search Options" tab should appear. Click on it to view the different ways you can configure your search:

![alt text](image-5.png)

You're only interested in file size at the moment, so click the "Size" dropdown and choose "Gigantic" to start a search for files over 4 GB.

![alt text](image-6.png)

The search can take some time, and multiple files may appear in your search, but we're only interested in the largest (which is almost 10 gigabytes):

![alt text](image-7.png)

Now that you know which file is causing the low-memory error, you can delete it by right-clicking the file in the search results, and selecting "delete".

Files over a certain size don't fit in the Windows "Recycle Bin", and can only be permanently deleted. After clicking "Continue", you'll see this message, indicating that the file is too large to recycle. Press "Yes" to delete permanently.

![alt text](image-8.png)


The file will delete, fixing the log issue! Note that the log will still remain in Event Viewer, because logs aren't deleted when the issues that caused them are removed.

### The remaining log entries

The rest of the logs involve issues that you have already successfully fixed in earlier labs in this course. Refer back to those lessons and labs to refresh yourself on the required steps, if you’re stuck:


### Module 1 Lab: Creating, Modifying, and Removing Files and Folders in Windows

In a previous lab, you found and deleted files. Review the lab in Module 1 titled Creating, Modifying and Removing Folders and Files in Windows to remove a corrupted file.

First, you will navigate to the Users directory. Then, find the document named corrupted file and delete it.


### Module 3 Lab: Software Packaging and File Archiving on Windows
In a previous lab, you updated out of date software. Review the lab in Module 3 titled Software Packaging and File Archiving on Windows to update the VLC media player.

You will need to update VLC. To do this, open the VLC Media Player, check for updates, and update VLC.


### Module 5 Lab: Maintain Efficient Process Utilization on Windows
In a previous lab, you used commands to do some process maintenance on Windows. Review the lab in module 5 titled Maintain Efficient Processes on Windows to find and terminate a malicious process.

Use the Windows PowerShell to search for the process titled totally_not_malicious. Next, use the taskkill command with the process ID to terminate the process. To verify that the process is no longer running, you can search for the process again. This should throw an error because no process by that name exists anymore, indicating that you've successfully ended it.

### Module 2 Lab: Creating, Modifying, and Removing File and Folder Permissions in Windows
In a previous lab, you learned how to manage user permissions on a Windows machine. You fixed permissions of some files and folders. Review the lab in module 2 to change the permissions of a secret file.

First, you need to navigate to the Users\Temp directory. Find the file named super_secret_file.txt and grant write permissions to everyone. You can view the permissions once they are granted to make sure it worked.

## Conclusion
Congrats! You've successfully used logs to track down and fix issues on a Windows machine. This is a crucial skill that you'll need to develop as an IT Support Specialist.

