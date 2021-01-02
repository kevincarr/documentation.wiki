 Setting up Git
Set up git to pull large repos.
1. $ `git config --global pack.windowMemory "100m"`
2. $ `git config --global pack.SizeLimit "100m"`
3. $ `git config --global pack.threads "1"`
4. $ `git config --global pack.window "0"`