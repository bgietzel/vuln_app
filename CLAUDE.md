# CLAUDE.md - AI Assistant Guide for vuln_app

## Project Overview

**Project Name:** vuln_app
**Repository:** http://local_proxy@127.0.0.1:65530/git/bgietzel/vuln_app
**Purpose:** An application containing **intentionally vulnerable code** for security testing, training, and educational purposes.

### Context for AI Assistants

This is an **authorized security testing and educational project**. The vulnerabilities in this codebase are:
- **Intentional** - designed for learning and testing
- **Documented** - each vulnerability should be clearly explained
- **Controlled** - meant for isolated environments only

**CRITICAL:** This code should NEVER be deployed to production or public-facing systems.

---

## Current Repository State

**Status:** Early stage / Initial setup
**Created:** November 3, 2025
**Current Branch:** `claude/claude-md-mi0uidfrm42wmd7v-019ekoUMK4gr68qT8oY4por8`

### What Exists Now
- README.md - Basic project description
- Git repository initialized
- Clean working directory

### What Needs to Be Built
The application code, structure, dependencies, and documentation are yet to be implemented.

---

## Planned Codebase Structure

As this project develops, consider organizing it with:

```
vuln_app/
├── src/                    # Source code with vulnerable examples
│   ├── vulnerabilities/    # Organized by vulnerability type
│   │   ├── injection/      # SQL injection, command injection, etc.
│   │   ├── xss/           # Cross-site scripting examples
│   │   ├── auth/          # Authentication/authorization flaws
│   │   ├── crypto/        # Cryptographic weaknesses
│   │   └── ...            # Other OWASP categories
│   └── safe/              # Optional: secure implementations for comparison
├── docs/                   # Documentation
│   ├── vulnerabilities/    # Detailed vulnerability explanations
│   └── setup.md           # Setup and usage instructions
├── tests/                  # Tests to verify vulnerabilities exist
├── config/                 # Configuration files
├── docker/                 # Docker setup for isolated testing
├── .gitignore             # Git ignore patterns
├── README.md              # Project description
├── CLAUDE.md              # This file
└── package.json|requirements.txt|pom.xml  # Dependencies (based on stack)
```

---

## Technology Stack

**Status:** Not yet determined

### Recommendations for Implementation

When choosing technologies, consider:

**Web Application Options:**
- **Node.js/Express** - Good for JavaScript injection, prototype pollution
- **Python/Flask/Django** - Good for template injection, deserialization
- **PHP** - Classic web vulnerabilities (SQL injection, file inclusion)
- **Java/Spring** - Enterprise vulnerabilities (XXE, deserialization)

**Database:**
- **SQLite** - Simple setup for SQL injection examples
- **PostgreSQL/MySQL** - More realistic production scenarios

**Containerization:**
- **Docker** - REQUIRED for isolation and safe testing environment

---

## Development Workflows

### Branch Strategy

- **Main branch:** `main` (not yet created)
- **Feature branches:** `claude/claude-md-*` for AI assistant work
- **Naming convention:** Features should describe vulnerability being added (e.g., `feature/sql-injection`, `feature/xss-reflected`)

### Git Workflow

1. **Develop on designated branch** (check task description for branch name)
2. **Commit frequently** with clear, descriptive messages
3. **Push to remote** when changes are complete
4. **Create PRs** for merging into main branch

### Commit Message Conventions

```
feat: add SQL injection vulnerability example
fix: correct XSS payload in comments section
docs: document CSRF vulnerability in profile update
test: add test case for authentication bypass
```

Use prefixes: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`

---

## Key Conventions for AI Assistants

### 1. Vulnerability Documentation

**REQUIRED:** Every vulnerability MUST be documented with:

```python
# VULNERABILITY: SQL Injection
# CATEGORY: CWE-89 - Improper Neutralization of Special Elements in SQL Command
# SEVERITY: Critical
# DESCRIPTION: User input directly concatenated into SQL query without sanitization
# EXPLOITATION: Submit SQL commands via 'username' parameter
# EXAMPLE: username=' OR '1'='1
# MITIGATION: Use parameterized queries or ORM
def vulnerable_login(username, password):
    query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"
    # ... execute query
```

### 2. Code Organization

- **One vulnerability per file/function** when possible
- **Clear naming** - function names should indicate vulnerability (e.g., `login_sql_injection()`)
- **Include both vulnerable and secure versions** for educational comparison
- **Add comments explaining the security flaw**

### 3. Security Considerations

**DO:**
- ✅ Document every vulnerability clearly
- ✅ Include mitigation guidance
- ✅ Add warnings about not using in production
- ✅ Provide safe testing instructions
- ✅ Use Docker for isolation
- ✅ Include security scanner configurations (SAST/DAST)

**DON'T:**
- ❌ Create vulnerabilities without documentation
- ❌ Include real credentials or secrets
- ❌ Implement destructive vulnerabilities (data wiping, system damage)
- ❌ Add vulnerabilities for DoS or mass exploitation
- ❌ Create evasion techniques for malicious purposes

### 4. Testing Approach

- **Unit tests** should verify vulnerabilities exist as intended
- **Integration tests** should demonstrate exploitation
- **Security scanner tests** should confirm detection by common tools
- **Include test payloads** for each vulnerability type

### 5. Documentation Standards

Every vulnerability category should have:
- **README.md** in its directory
- **Exploitation steps**
- **Expected behavior**
- **Detection methods**
- **Remediation guidance**

---

## Common Development Tasks

### Adding a New Vulnerability

1. **Research the vulnerability type** (CWE, OWASP references)
2. **Create directory structure** if needed
3. **Implement vulnerable code** with clear documentation
4. **Add secure alternative** for comparison
5. **Write tests** to verify exploitability
6. **Document** in README and inline comments
7. **Update main README** with new vulnerability listing

### Setting Up Development Environment

```bash
# Clone repository
git clone http://local_proxy@127.0.0.1:65530/git/bgietzel/vuln_app
cd vuln_app

# Create branch (if needed)
git checkout -b feature/your-feature-name

# Install dependencies (once defined)
# npm install  OR  pip install -r requirements.txt

# Run in Docker (recommended)
# docker-compose up

# Run tests
# npm test  OR  pytest
```

### Before Committing

**Checklist:**
- [ ] Vulnerability is clearly documented
- [ ] Code includes inline comments explaining the flaw
- [ ] Tests demonstrate the vulnerability
- [ ] No real secrets or credentials committed
- [ ] README updated if needed
- [ ] Code follows project conventions

---

## Environment Setup

### Required Tools
- **Git** - Version control
- **Docker** - Container isolation (CRITICAL for safety)
- **Code editor** - VS Code, vim, etc.
- **Language runtime** - Node.js, Python, Java, etc. (TBD)

### Environment Variables

When the project is implemented, document required environment variables:

```bash
# Example
DATABASE_URL=sqlite:///vuln_app.db
SECRET_KEY=intentionally_weak_key_for_demo
DEBUG=true
ENVIRONMENT=development
```

### Docker Setup

```dockerfile
# Future Dockerfile should:
# - Use minimal base image
# - Install dependencies
# - Expose necessary ports
# - Run with non-root user
# - Include network isolation
```

---

## Security Scanner Integration

### Recommended Tools to Test Against

- **SAST (Static Analysis):**
  - Bandit (Python)
  - ESLint with security plugins (JavaScript)
  - SonarQube
  - Semgrep

- **DAST (Dynamic Analysis):**
  - OWASP ZAP
  - Burp Suite
  - Nikto

- **Dependency Scanning:**
  - npm audit / pip-audit
  - Snyk
  - Dependabot

### Configuration

Add scanner configs to verify they detect your vulnerabilities:
- `.semgrep/` - Semgrep rules
- `.github/workflows/security.yml` - GitHub Actions security scans
- `sonar-project.properties` - SonarQube config

---

## Educational Resources

### Vulnerability Categories to Consider

Based on **OWASP Top 10** and **CWE Top 25**:

1. **Injection** (SQL, Command, LDAP, XPath)
2. **Broken Authentication**
3. **Sensitive Data Exposure**
4. **XML External Entities (XXE)**
5. **Broken Access Control**
6. **Security Misconfiguration**
7. **Cross-Site Scripting (XSS)**
8. **Insecure Deserialization**
9. **Using Components with Known Vulnerabilities**
10. **Insufficient Logging & Monitoring**
11. **CSRF (Cross-Site Request Forgery)**
12. **Path Traversal**
13. **Server-Side Request Forgery (SSRF)**
14. **Race Conditions**
15. **Business Logic Flaws**

### Reference Materials

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/) - Similar project
- [DVWA](https://github.com/digininja/DVWA) - Damn Vulnerable Web Application

---

## AI Assistant Guidelines

### When Working on This Project

1. **Understand the context** - This is educational, authorized security testing
2. **Always document vulnerabilities** - Never create undocumented flaws
3. **Include mitigations** - Always explain how to fix what you break
4. **Use TodoWrite** - Track tasks, especially for complex implementations
5. **Test thoroughly** - Verify vulnerabilities work as intended
6. **Commit frequently** - Clear, descriptive commit messages
7. **Ask questions** - If unclear about vulnerability requirements, ask the user

### Code Review Focus

When reviewing or adding code:
- **Verify vulnerability is intentional and documented**
- **Check that mitigation guidance is accurate**
- **Ensure code doesn't introduce unintended security issues**
- **Confirm tests adequately demonstrate the vulnerability**
- **Validate documentation completeness**

### Communication Style

- Be **clear and concise**
- **Explain security concepts** when adding vulnerabilities
- **Provide context** for why a vulnerability is dangerous
- **Suggest improvements** to documentation or structure
- **Reference CWE/CVE numbers** when applicable

---

## Troubleshooting

### Common Issues

**Issue:** Docker container won't start
**Solution:** Check port conflicts, review logs with `docker logs <container>`

**Issue:** Tests failing to exploit vulnerability
**Solution:** Verify payload syntax, check input sanitization, review request format

**Issue:** Security scanner not detecting vulnerability
**Solution:** Vulnerability may be too complex, scanner may need configuration, or implementation may need adjustment

---

## Project Roadmap

### Phase 1: Foundation (Current)
- [ ] Choose technology stack
- [ ] Set up basic project structure
- [ ] Create Docker environment
- [ ] Add .gitignore and basic configs

### Phase 2: Core Vulnerabilities
- [ ] Implement 5-10 common vulnerabilities
- [ ] Document each vulnerability
- [ ] Create exploitation tests
- [ ] Add security scanner configs

### Phase 3: Advanced Features
- [ ] Add more complex vulnerability chains
- [ ] Create interactive tutorials
- [ ] Build web interface for demonstrations
- [ ] Add CTF-style challenges

### Phase 4: Documentation & Polish
- [ ] Comprehensive documentation
- [ ] Video walkthroughs
- [ ] Automated testing
- [ ] Community contributions

---

## Contributing

### For AI Assistants

When making changes:
1. Review this CLAUDE.md file
2. Follow conventions outlined above
3. Use TodoWrite for task tracking
4. Commit with clear messages
5. Push to designated branch
6. Create PR with detailed description

### For Human Developers

This is an educational project. Contributions should:
- Add well-documented vulnerabilities
- Improve educational value
- Enhance testing capabilities
- Fix documentation issues
- Improve project structure

---

## License & Legal

**DISCLAIMER:** This application contains intentionally vulnerable code for educational purposes only.

- **DO NOT** deploy to production environments
- **DO NOT** use for malicious purposes
- **DO NOT** test against systems without authorization
- **USE ONLY** in isolated, controlled environments
- **FOLLOW** responsible disclosure practices

This project is intended for:
- Security training and education
- Penetration testing skill development
- Security tool testing and validation
- Research and academic purposes

---

## Contact & Support

**Repository Owner:** bgietzel
**Repository URL:** http://local_proxy@127.0.0.1:65530/git/bgietzel/vuln_app

For questions, issues, or contributions, use the repository's issue tracker.

---

## Version History

- **2025-11-15:** CLAUDE.md created - Initial documentation for AI assistants
- **2025-11-03:** Repository initialized

---

**Last Updated:** 2025-11-15
**Maintained By:** AI Assistants & Repository Owner
