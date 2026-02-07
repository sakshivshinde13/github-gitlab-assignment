## GitHub and GitLab practical assignment
### Part 1 : Github Tasks
#### Subtask 1 : Repository Setup 
##### create two repositories on GitHub :
* One public 
* One private 
### Step 1: Create GitHub Repositories
* Go to New repository
* Public repository : git-assignment-public-repo
* choose visibility - public
* Add Readme - on 
* Click on create repository
![alt text](<Screenshot 2026-02-03 151905.png>)
![alt text](<Screenshot 2026-02-03 152349.png>)
* Private repository : git-assignment-private-repo
* choose visibility - Private
* Add Readme - on 
* Click on create Repository
![alt text](<Screenshot 2026-02-03 152549.png>)
### Subtask 2: Local Development
#### Clone both repos on your local machine using HTTPS
##### In the private repo:
* Create a branch called dev 
* Add a few files (e.g., index.html , readme.md ) and make at least two commits
* push the dev branch to GitHub
### Step 1 : Clone both repos on Local Machine using HTTPS
* Go to Local machine
* select working folder 
* Click show more options
* Select git bash here option 
* use git clone 
![alt text](<Screenshot 2026-02-03 153659.png>)
### Step 2 : Go to VS code
* open VS code 
* Go to new terminal 
* Select Git bash
![alt text](<Screenshot 2026-02-03 153927.png>)
### Step 3 : Create dev branch in the Private repo
![alt text](<Screenshot 2026-02-03 154303.png>)
### Step 4 : Add files to Dev branch with two commits
* create index.html file
* Add some content to it 
* then add and commit the file
![alt text](<Screenshot 2026-02-03 155022.png>)
* After one commit add some content to the file
* again Add and commit the file
![alt text](<Screenshot 2026-02-03 155213.png>)
### Step 5 : Push the Dev branch to github 
![alt text](<Screenshot 2026-02-03 155706.png>)
#### Subtask 3 : Collaboration Workflow
* On GitHub, create a Pull Request PR to merge Dev into main
* Review and merge the PR
* Verify that changes are reflected in the main branch after merging
### Step 1 : Create a pull request on GitHub to merge Dev into main
* Select compare and pull request
* Click on Confirm merge
* So here dev is merge into main branch
![alt text](<Screenshot 2026-02-03 155819.png>)
![alt text](<Screenshot 2026-02-03 160721.png>)
### Part 2 : GitLab Tasks
#### Subtask 4 : GitLab Repository Setup
* Create a private repository on Gitlab
* Clone it on your local machine using SSH 
* Create a simple project structure(eg,src/app.py, docs/guide.md)
### Step 1 : Create a private repository
* Go to gitlab 
* Click on projects
* Create blank project
![alt text](<Screenshot 2026-02-03 163102.png>)
### Step 2 : Clone Repo on your local machine using SSH
![alt text](<Screenshot 2026-02-04 052742.png>)
### Step 3 : Create files inside the repo and push into GitLab
* Create src/app.py
* Create docs/guide.md
* Add it to Stagging area
* Commit it 
* Push into GitLab
![alt text](<Screenshot 2026-02-03 175526.png>)
![alt text](<Screenshot 2026-02-03 175645.png>)
#### Subtask 5 : Repository Mirroring 
##### Create a mirror setup :
* Set the GitHub private repo as the mirror of your GitLab repo

* Push some changes to GitLab and verify if the changes reflect in GitHub automatically.
* Optional: configure the mirror using Git remote push URL or GitLab CI if needed

### Step 1: Create Personal Access Token on GitHub
* Log in to GitHub
* Go to Settings → Developer settings
* Click Personal access tokens
* Select Tokens (classic)
![alt text](<Screenshot 2026-02-03 180043.png>)
* put here your github password to confirm access
![alt text](<Screenshot 2026-02-03 180218.png>)
* Create token - assignment-token
* Give expiration date there
* Select scopes:
✅ repo
* Click on generate token
* Generate and copy the token (save it securly)
![alt text](<Screenshot 2026-02-03 180440.png>)
### Step 1: Open Mirroring Settings in GitLab
* Open your GitLab project
* Go to Settings
* Click Repository
* Scroll down to Mirroring repositories
* Click on add new
![alt text](<Screenshot 2026-02-03 181001.png>)
* add github repository as a mirror
* Set Mirror direction to : Push
*  Authentication Using GitHub Token
* In Username, enter your GitHub username
* In Password, paste your GitHub Personal Access Token (PAT)
* Ensure token has:
✅ repo permission
* Finally select mirror repository
![alt text](<Screenshot 2026-02-03 181429.png>)
### Step 2 : Verify Repository Mirroring (GitLab → GitHub)
* Github before commit
![alt text](<Screenshot 2026-02-03 182236-1.png>)
* Make Changes in GitLab
* Open the project folder on your local system
* Create or edit a file:
* then add it to stagging area using (git add .)
* Finally commit
* Git push
![alt text](<Screenshot 2026-02-03 182343-2.png>)
![alt text](image.png)
### Step 3: Verify Changes in GitHub
* Open the GitHub repository in browser
* Refresh the page
* Confirm that mirror-test.txt is visible with updated content
![alt text](image-1.png)
#### Subtask 6: Access Control
* Invite your friend to the GitLab private repository:
* Assign them the Guest role initially, observe the access
* Then change their role to Developer, and let them push one file
### Step 1 : Invite your friend to the GitLab repo as a Guest 
* Open GitLab 
* Go inside GitLab private repo
* Click Invite team members
* Enter the GitLab username or email
* Set the role to Guest
* Click Invite
![alt text](<Screenshot 2026-02-03 184857-1.png>)
### Step 2: Verify Guest Access
* The invited user can:
* View repository files
* The user cannot push changes
### Step 3: Change User Role to Developer

* Change role from Guest to Developer
* Save changes

![alt text](<Screenshot 2026-02-03 184857.png>)
 * Invite members 
 * Add username or email
 * Select role as a Developer
 * Give Access Expiration date
 * then clickt invite 
 ![alt text](<Screenshot 2026-02-03 212429.png>)
 ### Step 4: Allow Developer to Push Changes
* The developer successfully:
* Cloned the repository
* Created a new test branch
* Added index.html file
* Committed changes
* Pushed the branch to GitLab
 ![alt text](<WhatsApp Image 2026-02-03 at 19.39.10.jpeg>)
 ### Step 5 : Final Verification
* Open the GitLab repository in the browser
* Refresh the repository page
* Navigate to the branch dropdown
* Select the test branch

 ![alt text](<Screenshot 2026-02-03 193627.png>)
* The test branch is now visible in GitLab, confirming that:
* The developer successfully pushed the branch
* Access control is working correctly
* GitLab received the changes without errors
 ![alt text](<Screenshot 2026-02-03 193840.png>)
 
 ### Summary : 
 This project demonstrates practical usage of Git, GitHub, and GitLab for version control and collaborative development.
 *  In Part 1, two repositories (one public and one private) were created on GitHub and cloned locally using HTTPS. A dev branch was created in the private repository, files such as index.html and README.md were added, and multiple commits were made. The dev branch was then pushed to GitHub, and a pull request was created to merge it into the main branch. After review and merge, the changes were successfully reflected in the main branch, demonstrating a proper GitHub collaboration workflow.

* In Part 2, a private repository was created on GitLab and cloned using SSH authentication. A simple project structure was added and committed. Repository mirroring was configured so that the GitLab repository automatically pushed changes to a private GitHub repository using a GitHub Personal Access Token. Access control was implemented by inviting a user with Guest permissions and later upgrading the role to Developer. The developer cloned the repository, created a test branch, added an index.html file, committed the changes, and pushed the branch to GitLab. After refreshing the repository, the new branch was visible, confirming that SSH authentication, repository mirroring, and role-based access control were successfully implemented. This project reflects real-world DevOps version control and collaboration practices.