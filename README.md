## To-do
https//: GitHub.com/mbinabdulkhalime2144c5ec2a43532e7b384949e985a5c79c6dc8d
# 1. Install Node.js (v22 LTS) and npm
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs

# 2. Create a project folder and initialize Playwright
mkdir my-e2e-tests && cd my-e2e-tests
npm init -y
npm init playwright@latest

# 3. Install headless browsers and Ubuntu OS libraries (libgbm, libnss3, etc.)
npx playwright install --with-deps
