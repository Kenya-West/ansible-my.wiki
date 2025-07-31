## Preparing Ansible Environment

1. **Clone the repository** and switch to the desired branch to freeze your repository state:
   ```bash
   git clone https://github.com/Kenya-West/ansible-my.git
   cd ansible-my
   git checkout my-branch
   ```

2. **Install Ansible dependencies** from the `requirements.yaml` file:
   ```bash
   ansible-galaxy install -r roles/requirements.yaml
   ```

3. **Install development tools** (optional, but makes development easier):
   ```bash
   sudo apt update && sudo apt install pipx -y
   pipx install ansible-dev-tools
   pipx install ansible-lint
   pipx inject --include-apps ansible-lint ansible
   ```