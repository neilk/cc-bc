# CLAUDE.md - Sample Configuration

This is a sample CLAUDE.md file that demonstrates how to configure Claude Code for your project.

## Project Overview

This is an experimental repository for testing Claude Code features. The CLAUDE.md file provides context and instructions that help Claude work more effectively with your codebase.

## Development Guidelines

### Code Style
- Use clear, descriptive variable names
- Keep functions small and focused
- Add comments only when the logic isn't self-evident
- Follow existing patterns in the codebase

### Commit Messages
- Use conventional commit format: `type(scope): description`
- Types: feat, fix, docs, refactor, test, chore
- Keep the subject line under 72 characters
- Example: `feat(auth): add user login functionality`

## Project-Specific Instructions

### When working with this codebase:
1. Always run tests before committing changes
2. Update documentation when adding new features
3. Check for security vulnerabilities in dependencies
4. Maintain backwards compatibility unless explicitly told otherwise

### Common Commands
```bash
# Run tests
npm test

# Build the project
npm run build

# Lint code
npm run lint

# Format code
npm run format
```

## Testing Strategy

- Write unit tests for all new functions
- Ensure test coverage remains above 80%
- Include integration tests for API endpoints
- Test edge cases and error handling

## Architecture Notes

### Directory Structure
```
/src        - Source code
/tests      - Test files
/docs       - Documentation
/config     - Configuration files
```

### Key Patterns
- Use dependency injection for testability
- Prefer composition over inheritance
- Keep business logic separate from framework code

## Security Considerations

- Never commit secrets or API keys
- Validate all user input
- Use parameterized queries for database operations
- Keep dependencies up to date
- Follow OWASP security guidelines

## Performance Guidelines

- Profile before optimizing
- Cache expensive computations
- Use pagination for large data sets
- Minimize database queries
- Consider memory usage for large operations

## Documentation Standards

- Document all public APIs
- Include usage examples
- Keep README.md up to date
- Add inline comments for complex logic
- Maintain a CHANGELOG.md

## Questions and Support

If you encounter issues or have questions:
1. Check existing documentation
2. Search closed issues
3. Ask in team chat
4. Create a new issue if needed

---

**Note**: This is a sample CLAUDE.md file. Customize it based on your project's specific needs, architecture, and development practices.
