# Lambda : FileMove

# Input Parameters 
  1. "source": source bucket
  2. "destination": destination bucket

# Process
1. Created a S3 Trigger i.e if a file is added to source bucket , lambda will be executed
2. Create a environment variable i.e bucket_destination which has the path of file transferred
3. Moving files from source to a particular folder in another bucket 

# Lambda: SplitFiles-rush

## Input Parameters:
1. source_bucket - 
2. split_files_folder - folder to which files will be placed after splitting
3. files_pickup_folder - actual files fetching folder

#Process
1. files are picked from processData-dev bucket from NdjsonFiles folder iteratively
2. Each file is passed through a logic as below
	1. if record count in a file is greater than 1000 , a new file with name 
	FILENAME_INITIAL_RECORD_COUNT_INITIAL_RECORD_COUNT+1000.ndjson is saved i.e patient_history_1001-2001.ndjson
	2. Subsequent files are created as per record count of actual filename
	3. if record size is less than 1000 , then one file is created and saved as filename_0_RECORD_COUNT.NDJSON
3. Actual file is deleted once all the steps are performed

# Lambda 2:ProcessData

## Input Parameters:
 1. "source_bucket" : bucket from which files will be fetched
 2. "error_bucket" : placing error logs 
 3. "final_bucket" : in case of success , files should be placed here
 4. "file_pickup_folder" : files pick up folder for ndjson file
## Process
 1. Logging to healthlake store
 2. Fetching files from split folder
	1. Saving each record to healthlake
	2. Incase of any error
		1. Status code 200 - data saved to data store
		2. Status code 400 - new error file is created with filename - error_bad_record_CURRENT_TIMESTAMP.log
		3. Status code other than 400 - new error file is created with filename - error_unprocessed_CURRENT_TIMESTAMP.log
 3. All the error files are saved in the error_bucket and file structure is followed as below
"ErrorFiles/"+str(year)+"/"+str(month)+"/"+str(day)+"filename_CURRENT_TIMESTAMP".log

# Reprocessingdata-rush

# Input parameters
1. "source_bucket": source bucket name,
2. "error_bucket": error bucket name,
3. "final_bucket": final successfull filesuploaded bucket name,
4. "error_folder_name_inside_bucket":"ErrorLogFiles"


## Process
1. All the error files of that particular day are picked . Folder structure is as below
"ErrorLogFiles/"+str(year)+"/"+str(month)+"/"+str(day)+"/")
2. All the records in error file is accessed iteratively . Below are the conditions on which data is saved
	1. if status code is 200, then count of successfull records transferred to healthlake is saved
	2. if status code is 400 , which denotes bad request , these data points are left alone
	3. if status code is other than 400 which denotes record is unprocessed due to some issues at API level.These records
	are saved in another file and file is named as OLD_fILENAME__attempted_at_CURRENT_TIMESTAMP.log
3.Finally the error file is deleted after following all the steps


