## 📋 Pull Request

### Linked Issue
Closes #<!-- Issue number, e.g. #12 -->

### FR Reference
`FR-XXX` <!-- e.g. FR-001, FR-020 — the functional requirement this PR addresses -->

---

### 📝 Description
<!-- What does this PR do? Why is this change needed? Be concise but complete. -->


---

### 🔍 Type of Change
- [ ] ✨ New feature (non-breaking change that adds functionality)
- [ ] 🐛 Bug fix (non-breaking change that fixes an issue)
- [ ] 💥 Breaking change (fix or feature that would cause existing functionality to change)
- [ ] 🏗️ Infrastructure / DevOps (pipeline, IaC, config changes)
- [ ] 📚 Documentation only
- [ ] ♻️ Refactor (no feature/fix change)
- [ ] 🧪 Tests only

---

### ✅ Definition of Done Checklist
- [ ] Code builds locally without errors (`dotnet build`)
- [ ] All existing unit tests pass (`dotnet test`)
- [ ] New unit tests written for new logic (target: ≥70% coverage on Domain/Application)
- [ ] No secrets, connection strings, or API keys committed
- [ ] `appsettings.Development.json` is NOT committed (check `.gitignore`)
- [ ] Code follows project naming conventions and Clean Architecture boundaries
- [ ] EF Core migration added if schema changes are included
- [ ] Swagger/OpenAPI docs updated if new API endpoints added
- [ ] SRS / docs updated if requirements have changed

---

### 🧪 Testing Notes
<!-- How was this tested? What scenarios were covered? -->
- [ ] Tested locally on Development environment
- [ ] Unit tests cover happy path and edge cases
- [ ] Integration test added (if applicable)

---

### 📸 Screenshots (if UI change)
<!-- Add before/after screenshots for any frontend changes -->

---

### ⚠️ Notes for Reviewer
<!-- Anything the reviewer should pay special attention to? Known limitations? -->
