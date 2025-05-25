# Workflow Commands Reference

### Starting a new cycle
```bash
# Archive previous cycle (optional)
git checkout cycle-1
git tag cycle-1-complete
git push origin cycle-1-complete

# Create new cycle branch
git checkout main
git pull origin main
git checkout -b cycle-2
git push -u origin cycle-2
```

### Working on features during a cycle
```bash
# Create feature branch from cycle branch
git checkout cycle-2
git pull origin cycle-2
git checkout -b feature/rider-comparison
git push -u origin feature/rider-comparison

# When ready, merge back to cycle branch
git checkout cycle-2
git merge feature/rider-comparison
git push origin cycle-2
```

### Bug fixes during cooldown
```bash
# Create bug fix branch from cooldown
git checkout cooldown
git pull origin cooldown
git checkout -b fix/performance-issue
git push -u origin fix/performance-issue

# Merge to cooldown, then PR to main
git checkout cooldown
git merge fix/performance-issue
git push origin cooldown
# Create PR: cooldown → main
```

### End of cycle - shipping to production
```bash
# Create PR from cycle branch to main
# After PR approval and merge:
git checkout main
git pull origin main
git tag cycle-2-shipped
git push origin cycle-2-shipped
```

### Emergency Hotfix Process
```bash
# For critical production issues
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug
# Fix the issue
git push -u origin hotfix/critical-bug
# Create PR directly to main (bypass normal cycle flow)
```