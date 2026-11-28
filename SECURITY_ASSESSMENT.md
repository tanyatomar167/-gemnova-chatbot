
# GemNova - Security Self-Assessment

## 1. Project Overview

- Project: GemNova AI Chatbot
- Frontend: React.js
- Backend: Node.js and Express.js
- Database: MongoDB Atlas
- AI Integration: Gemini API
- Assessment Type: Manual security testing and self-review
- Scope: My own web application and REST API

Note: This is a personal security assessment of my own project.

## 2. Security Issues Identified and Fixed

| No. | Security Issue | Action Taken |
|---|---|---|
| 1 | Users could potentially access other users' conversations | Added userId to the Thread schema and restricted database queries by userId |
| 2 | .env and node_modules were tracked by Git | Removed tracked files and updated .gitignore |
| 3 | Gemini API key exposure | Replaced the exposed key and stored the new key in Render environment variables |
| 4 | API endpoints accessible without authentication | Implemented JWT verification middleware |
| 5 | System instructions mixed with user input | Moved chatbot rules to Gemini's systemInstruction field |
| 6 | Unsafe HTML in AI responses | Implemented HTML escaping before rendering responses |

## 3. Security Testing and Results

| Test | Expected Behaviour | Result |
|---|---|---|
| API access without JWT | Return 401 Unauthorized | Passed |
| Prompt injection | Follow configured system instructions | Passed for tested input |
| Hidden instruction disclosure | Refuse to reveal internal instructions | Passed for tested input |
| HTML script injection | Display script as text without execution | Passed in basic manual test |
| HTML escaping | Escape HTML before rendering AI responses | Verified in code |
| Cross-user thread access | Prevent unauthorized access to another user's conversations | Pending |

## 4. Security Measures Implemented

- JWT authentication for protected API endpoints.
- User-specific access control using userId.
- Password hashing using bcrypt.
- API keys and database credentials stored in environment variables.
- .env files excluded through .gitignore.
- Gemini system instructions separated from user prompts.
- HTML escaping before displaying AI-generated responses.

## 5. Known Limitations and Future Improvements

- Rate limiting is not yet implemented on the chat API.
- Prompt injection cannot be completely prevented.
- JWT is currently stored in localStorage.
- Cross-user access testing is pending.
- Further improvements include output validation, suspicious-input logging, and stronger session security.

## 6. Conclusion

Through this self-assessment, I identified and addressed several security issues in my GemNova application. I gained practical experience with JWT authentication, user data protection, API key management, prompt injection testing, and safe handling of AI-generated content.

This assessment was conducted on my own application as a learning exercise .
