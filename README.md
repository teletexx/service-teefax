
# Contributor Setup

The Teefax repository has moved from Subversion to GitHub. Your old SVN username and password will no longer work. Follow the steps below to get set up and start pushing updates.

## Request Repository Access

* Create a free account at GitHub if you do not already have one.
* Send your GitHub username to the peterk.vt80@gmail.com to be added as a collaborator.
* Accept the email invitation from GitHub once your access has been granted.

## Uploading pages via browser

The easiest way to add or modify pages if you have never used git before is through the GitHub webpage.

Click the `Add file` dropdown at the top of the service-teefax repository page, and select upload files.

Drag and drop your .tti files, add a sensible commit message in the box below, and click Commit changes.

## Uploading pages directly using git

### Clone the Repository

Choose one of the methods below to download the repository to your computer.

Option A: GitHub Desktop (Recommended for Windows & Mac)

No command line or SSH keys required.
	* Download and install GitHub Desktop.
	* Open the app and sign in to your GitHub account via your web browser.
	* Go to File → Clone Repository, select teletexx/service-teefax, and choose a local folder on your computer.

Option B: Command Line (Linux, Mac, or Windows)

* Using HTTPS (easiest): Git will prompt you to authenticate via your browser the first time you push.
```
git clone https://github.com/teletexx/service-teefax.git
```
* Using SSH: If you have already added an SSH key to your GitHub account, clone with:
```
git clone git@github.com:teletexx/service-teefax.git
```

### Saving and Uploading Changes

* In GitHub Desktop:
	* Click Fetch origin before editing to make sure you have the latest pages.
	* Edit your .tti files in your local folder.
	* Enter a short summary in the bottom-left box, click Commit to master, and click Push origin.
* In the Command Line:
	```
	git pull
	git add .
	git commit -m "Describe your update"
	git push
	```
