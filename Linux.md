# Linux & HDFS Cheat Sheet
## Linux Commands
1. Run an interactive Ubuntu Docker container: docker run -it ubuntu  
2. Create a folder: mkdir folder_name  
3. Move to the created folder: cd folder_name  
4. Go to parent folder: cd ..  
5. Go to home directory: cd ~  
6. Check current working directory: pwd  
7. List files and folders: ls  
8. List files with details (permissions, owner, size, date): ls -l  
9. List all files including hidden ones: ls -a  
10. Create a file: touch file1.txt  
11. View file content: cat file1.txt  
12. Write content using vi editor: vi file1.txt (Press i to insert, Esc then :wq! to save and exit)  
13. Write content using echo command: echo "good morning" >> file2.txt  
14. Copy a file: cp file2.txt file3.txt  
15. Copy a folder recursively: cp -r folder_name /destination_folder/  
16. Move a file to another folder: mv file2.txt /destination_folder/  
17. Rename a file: mv file2.txt file_renamed.txt  
18. Delete a file: rm file3.txt  
19. Delete a folder and all its contents: rm -r folder_name  
20. View first few lines of a file: head file2.txt  
21. View last few lines of a file: tail file2.txt  
22. Count words in a file: wc -w file2.txt  
23. Count characters in a file: wc -c file2.txt  
24. Change file permissions: chmod 777 file2.txt  
25. Check file permissions: ls -l  
26. Example of custom permissions: chmod 761 file2.txt  
27. Schedule a cron job: crontab -e  
    - Example cron job to copy file1.txt to file2.txt every 2 minutes:  
      */2 * * * * cp /schedule_jobs/file1.txt /schedule_jobs/file2.txt  
    - Cron format: Minute Hour Day_of_Month Month Day_of_Week command  
    - `*` = every value, `*/2` = every 2 minutes  
28. Show disk usage: df -h  
29. Show folder/file size: du -h folder_name  
30. Find a file: find /path -name "file1.txt"  
31. Search text inside a file: grep "text_to_search" file1.txt  

### Copy vs Move
32. Copy a file: cp source_file destination_file → original stays, new copy created  
33. Move a file or folder: mv source_file /destination_folder/ → original removed, relocated  
34. Rename a file/folder: mv old_name new_name → changes name in same location

## HDFS Commands
35. List files and directories in HDFS: hdfs dfs -ls /path/to/directory  
    - Example: hdfs dfs -ls /user/hadoop/
36. Create a directory in HDFS: hdfs dfs -mkdir /path/to/directory  
    - Example: hdfs dfs -mkdir /user/hadoop/new_folder
37. Create directories recursively in HDFS: hdfs dfs -mkdir -p /path/to/parent/directory  
    - Example: hdfs dfs -mkdir -p /user/hadoop/data/2025
38. Remove an empty directory in HDFS: hdfs dfs -rmdir /path/to/directory  
    - Example: hdfs dfs -rmdir /user/hadoop/old_folder
39. Remove a file or directory in HDFS: hdfs dfs -rm /path/to/file  
    - Example: hdfs dfs -rm /user/hadoop/file1.txt
40. Copy file from local to HDFS: hdfs dfs -copyFromLocal /local/path/file /hdfs/path/  
    - Example: hdfs dfs -copyFromLocal /home/user/file1.txt /user/hadoop/
41. Move file from local to HDFS: hdfs dfs -moveFromLocal /local/path/file /hdfs/path/  
    - Example: hdfs dfs -moveFromLocal /home/user/file2.txt /user/hadoop/
42. Copy file from HDFS to local: hdfs dfs -copyToLocal /hdfs/path/file /local/path/  
    - Example: hdfs dfs -copyToLocal /user/hadoop/file1.txt /home/user/
43. Move file from HDFS to local: hdfs dfs -moveToLocal /hdfs/path/file /local/path/  
    - Example: hdfs dfs -moveToLocal /user/hadoop/file2.txt /home/user/
44. Change HDFS file or directory permissions: hdfs dfs -chmod 755 /path/to/file  
    - Example: hdfs dfs -chmod 755 /user/hadoop/file1.txt
45. Change owner or group of HDFS file/directory: hdfs dfs -chown user:group /path/to/file  
    - Example: hdfs dfs -chown hadoop:hadoop /user/hadoop/file1.txt
46. Rename a file or directory in HDFS: hdfs dfs -rename /path/to/old /path/to/new  
    - Example: hdfs dfs -rename /user/hadoop/file1.txt /user/hadoop/file_renamed.txt
47. Display content of a file in HDFS: hdfs dfs -cat /path/to/file  
    - Example: hdfs dfs -cat /user/hadoop/file1.txt
48. Get detailed status of a file/directory in HDFS: hdfs dfs -stat /path/to/file  
    - Example: hdfs dfs -stat /user/hadoop/file1.txt
49. Check disk usage for a file/directory: hdfs dfs -du /path/to/file  
    - Example: hdfs dfs -du /user/hadoop/file1.txt
50. Check disk usage for directory recursively: hdfs dfs -dus /path/to/directory  
    - Example: hdfs dfs -dus /user/hadoop/  

## Copying/Moving Files Explanation
- Copy (`cp` / `hdfs dfs -copyFromLocal`): Original file remains, new copy created.  
- Move (`mv` / `hdfs dfs -moveFromLocal`): Original file removed from source, placed in destination.  
- Rename (`mv` / `hdfs dfs -rename`): Changes the name in the same location.

## SCP Example (Copy from local to remote server)
- Copy local file to server: `scp /local/path/file user@server:/remote/path/`  
- Example: `scp file1.txt hadoop@192.168.1.100:/home/hadoop/`  
- Then you can put it into HDFS: `hdfs dfs -put /home/hadoop/file1.txt /user/hadoop/`
