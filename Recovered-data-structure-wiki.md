In this wiki, we are going to demonstrate the structure of our recovered data from the corpora (AMI right now and hopefully, ICSI in future).

# Output
The output folder will contain one folder for each meeting with its name.
## Meeting
Each meeting folder includes a variable number of files, depends on the types of data that are available for that meeting and the speakers participated.
### Topic Segmentation
First and the one necessary thing for a meeting is the topic segmentation. if a meeting doesn't have any, no folder will be created for it. So every folder in the output, at least, contain two main files **conv_by_topic** and **topic_descriptions**.
#### conv_by_topic
This file simply contains the meeting description, segmented by topic and at the start of each line, its speaker is identified. different segments are separated by a blank line.
#### topic_descriptions
For every segment in the **conv_by_topic**, is a line in **topic_descriptions** respectively. Description annotation belongs to the corpus itself. For AMI, there are 27 default topic description available in file **default-topics.xml** in folder **ontologies**, which are used for describing everey segments topic. Besides, for some segments, there is a manually written description. Both of these descriptions are written in **topic_descriptions**, with the format of *defualt_desc: manual_desc*.