# EC2-Placement-Groups-Hands-On
Detailed walkthrough of creating a EC2 placement group

Search EC2 in the management console

<img width="982" height="1080" alt="image" src="https://github.com/user-attachments/assets/bddbb610-673a-4fab-8268-ab0e04dba776" />

Next in the left navigstion pane scroll down and elect Placement Groups

<img width="948" height="1056" alt="image" src="https://github.com/user-attachments/assets/88c78040-085e-4732-acf2-d46a23216a18" />

Select create placement group

<img width="928" height="1056" alt="image" src="https://github.com/user-attachments/assets/e1d63293-d221-46d1-ad1d-b044421869f7" />

For this first setup, I named the placement group my-high-performance-group, chose Cluster as the placement strategy, and then clicked Create group in the bottom right

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2bbd2fa7-7680-49cb-b7c3-f5b74e110f96" />

The placement group has now been created

<img width="969" height="1080" alt="image" src="https://github.com/user-attachments/assets/f7a3bdfe-f2db-45cb-9a7f-52234a557c5a" />

I then created a second placement group titled my-critical-group and selected Spread as my  placement strategy. I was then prompted to select a Spread level and chose Rack and continued by right-clicking Create group 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1c348cac-195a-4544-865d-a706506a19c1" />

Second group is now successfully created

<img width="960" height="1080" alt="image" src="https://github.com/user-attachments/assets/18a78c00-120e-4827-9679-402857c45aa3" />

To wrap up, I made a third group called my-distributed-group and picked Partition for the placement strategy—where you can choose anywhere from 1 to 7 partitions—going with 4 for this example and selecting create group to finalize the creation

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/acc3cee2-100e-45a2-9713-a9a85f47d776" />

The third group is now created

<img width="964" height="1080" alt="image" src="https://github.com/user-attachments/assets/fccd5b01-4151-4274-9e2e-d214c602f1da" />

Now that three groups are created, I will demonstrate how to launch an instance in a group. Select instances in the left navigation pane and right-click launch instances

<img width="943" height="1056" alt="image" src="https://github.com/user-attachments/assets/0dd8423b-d09e-4c85-9ade-e03fb818908e" />

Scroll down until you Advanced details and under that tab there is a drop-down arrow named Placement group name where you can select from your created placement groups

<img width="960" height="1086" alt="image" src="https://github.com/user-attachments/assets/574efcbb-1d15-4e8f-a849-466e7409b0a1" />

<img width="961" height="1080" alt="image" src="https://github.com/user-attachments/assets/ef33c71d-1c2c-42ab-8eb1-496085869902" />
