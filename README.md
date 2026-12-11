Contributor Setup

The Teefax repository has moved from Subversion to GitHub. Your old SVN username and password will no longer work. Follow the steps below to get set up and start pushing updates.

1. Request Repository Access

1. Create a free account at GitHub if you do not already have one.
2. Send your GitHub username to the peterk.vt80@gmail.com to be added as a collaborator.
3. Accept the email invitation from GitHub once your access has been granted.

2. Clone the Repository

Choose one of the methods below to download the repository to your computer.

Option A: GitHub Desktop (Recommended for Windows & Mac)

No command line or SSH keys required.
1. Download and install GitHub Desktop.
2. Open the app and sign in to your GitHub account via your web browser.
3. Go to File → Clone Repository, select teletexx/service-teefax, and choose a local folder on your computer.

Option B: Command Line (Linux, Mac, or Windows)

• Using HTTPS (easiest): Git will prompt you to authenticate via your browser the first time you push.bash
git clone https://github.com/teletexx/service-teefax.git
Use code with caution.
• Using SSH: If you have already added an SSH key to your GitHub account, clone with:bash
git clone git@github.com:teletexx/service-teefax.git
Use code with caution.

3. Saving and Uploading Changes

• In GitHub Desktop:
	1. Click Fetch origin before editing to make sure you have the latest pages.
	2. Edit your .tti files in your local folder.
	3. Enter a short summary in the bottom-left box, click Commit to master, and click Push origin.
• In the Command Line:bash
git pull
git add .
git commit -m "Describe your update"
git push
Use code with caution.
