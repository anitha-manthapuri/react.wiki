# Git commands


```
echo "# react" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/anitha-manthapuri/react.git
git push -u origin master
```


# Git Configuration

As you read briefly in Getting Started, you can specify Git configuration settings with the git config command. One of the first things you did was set up your name and email address:

```
$ git config --global user.name "anitha-manthapuri"
$ git config --global user.email anitha.manthapuri@gmail.com
```

# Generating a new SSH key

1. Open Git Bash.

Paste the text below, substituting in your GitHub email address.
```
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
This creates a new ssh key, using the provided email as a label.
```

2. Generating public/private rsa key pair.
```
When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.
```

3. Enter a file in which to save the key (/c/Users/you/.ssh/id_rsa):[Press enter]
```
At the prompt, type a secure passphrase. For more information, see "Working with SSH key passphrases".
Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
```
https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key

# Adding a new SSH key to your GitHub account

1. Copy the SSH key to your clipboard.

If your SSH key file has a different name than the example code, modify the filename to match your current setup. When copying your key, don't add any newlines or whitespace.
```
$ clip < ~/.ssh/id_rsa.pub
# Copies the contents of the id_rsa.pub file to your clipboard
```
Tip: If clip isn't working, you can locate the hidden .ssh folder, open the file in your favorite text editor, and copy it to your clipboard.

2. In the upper-right corner of any page, click your profile photo, then click Settings.

3. Settings icon in the user bar
In the user settings sidebar, click SSH and GPG keys.

4. Authentication keys
Click New SSH key or Add SSH key.

5. SSH Key button
In the "Title" field, add a descriptive label for the new key. For example, if you're using a personal Mac, you might call this key "Personal MacBook Air".

6. Paste your key into the "Key" field.

The key field
Click Add SSH key.

7.The Add key button 

https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account
