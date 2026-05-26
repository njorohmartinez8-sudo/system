# system
git init

# 2. Create the homepage README file with a title
echo "# Final Year Project Management System" > README.md

# 3. Create a blank .gitignore file
touch .gitignore

# 4. Add all files to the staging area
git add .

# 5. Commit the files with a professional message
git commit -m "Initial commit: Added README and blank .gitignore"

# 6. Rename your default branch to main
git branch -M main

# 7. Link your local folder to your GitHub repository online
# (Replace the URL with your actual GitHub repository URL)
git remote add origin https://[github.com/YOUR_USERNAME](https://github.com/njorohmartinez8-sudo/system.git)/system 
# 8. Push the code to GitHub securely
git push -u origin main
