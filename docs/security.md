# Security and Privacy

## 1. Security Philosophy

The project follows a local-first approach to AI inference and document management.

Its primary objectives are:

- Local model execution.
- Privacy-conscious document handling.
- Restricted access to local services.
- Minimal exposure of personal information.
- Protection of credentials and configuration files.

## 2. Local Inference

Language models are executed through a locally hosted inference service.

This avoids sending ordinary model prompts to an external AI inference provider.

However, local inference does not automatically guarantee that every component of the application is offline.

Review the network behaviour of the workspace and its dependencies.

## 3. Ollama API Security

The local Ollama API does not provide built-in authentication.

Avoid exposing it directly to untrusted networks.

Check listening services:

```bash
sudo ss -ltnp
```

Verify that the service is accessible only through intended interfaces.

Do not change network bindings without understanding the security implications.

## 4. Credentials and Secrets

Never publish:

- Passwords.
- API keys.
- Authentication tokens.
- Private SSH keys.
- Private certificates.
- Personal environment files.
- Sensitive logs.

Store credentials outside the public repository.

## 5. Personal Documents

Personal documents and knowledge bases should remain outside public repositories.

Avoid publishing:

- Research notes containing private information.
- Personal PDFs.
- Private datasets.
- Application databases.
- Conversation histories.
- Backups.

## 6. Git Repository Protection

A `.gitignore` file should exclude sensitive files and local data.

Example:

```gitignore
.env
.env.*
!.env.example

venv/
.venv/
__pycache__/

*.log
*.db
*.sqlite
*.sqlite3

personal/
private/
documents/
knowledge/
backups/

*.pem
*.key
secrets/

.DS_Store
Thumbs.db
```

Important: `.gitignore` does not remove files that have already been committed.

Review repository history before making the repository public.

## 7. SELinux

Check SELinux status:

```bash
getenforce
```

An enforcing configuration is recommended.

Avoid disabling security controls simply to resolve application permission issues.

## 8. Application Permissions

Review permissions before enabling application features that can:

- Execute terminal commands.
- Access local files.
- Modify documents.
- Access external services.
- Execute generated code.

Use restricted permissions whenever possible.

## 9. Updates and Maintenance

Keep the following updated:

- Operating system.
- Ollama.
- Odysseus.
- Python dependencies.
- Browser.
- Security-related packages.

Review upstream changes before updating the application.

## 10. Backup Considerations

Maintain backups of important configuration and personal data.

Keep private backups outside public repositories.

Protect backup copies using appropriate access controls and encryption.

## 11. Responsible AI Usage

AI-generated answers may contain incorrect information.

Review generated code, research and technical explanations before relying on them.

For laboratory and other practical activities, follow established safety procedures and verify technical instructions independently.
