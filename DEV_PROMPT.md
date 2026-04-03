# Gmail Client Module — Development Prompt

**Copy and paste this entire prompt into an AI assistant to build the gmail-client module.**

---

## CONTEXT

You are building a Python library called `gmail-client` for the Superior Networks MSP.

**Purpose:** Provide a clean Python wrapper around the Gmail API so developers can fetch labels, counts, messages, and search without writing raw Google API code.

**Your MSP's Setup:**
- OAuth 2.0 Client (installed app type)
- Scopes needed:
  - `https://www.googleapis.com/auth/gmail.readonly` (read labels, messages)
  - `https://www.googleapis.com/auth/gmail.labels` (create/modify labels)
- Token storage: `/root/.openclaw/SNDayton/google_tokens.json`
- Token format: `{"installed": {"client_id": "...", "refresh_token": "..."}}`

**Your Email Account:**
- Email: dhenderson@superiornetworks.biz
- Labels tracked: Inbox, Procurement, Vendors, Clients, Financial, Tax, Spam, Drafts

---

## REQUIREMENTS

### 1. Class Structure

Build a `GmailClient` class with these methods:

**Initialization:**
```python
def __init__(self, token_dict=None, token_file_path=None)
```
- Accept token_dict OR token_file_path (not hardcoded)
- Auto-load from file if path provided
- Auto-refresh if token expired
- Store credentials for all API calls

**Label Methods:**
```python
def get_labels() → list[dict]  # Returns all labels with IDs
def get_label_id(label_name: str) → str  # Get ID by name (e.g., "INBOX")
def get_label_count(label_id: str) → dict  # {"total": N, "unread": M}
def get_all_label_counts() → dict  # {label_name: {"total": N, "unread": M}, ...}
```

**Message Methods:**
```python
def get_messages(label_id: str, max_results=10) → list[dict]
def get_message(message_id: str) → dict  # Full message with headers, body
def search_messages(query: str, max_results=10) → list[dict]  # e.g., "from:client@example.com"
def get_unread_count() → int  # Total unread across all labels
```

**Thread Methods:**
```python
def get_thread_count(label_id: str) → int  # Number of message threads
```

### 2. Authentication & Token Management

- Accept pre-loaded token_dict (from token_manager module)
- OR load from file (if token_file_path provided)
- Detect if token expired (check expiry timestamp)
- Auto-refresh if expired using refresh_token
- Save refreshed token back to file

**Token Format Expected:**
```json
{
  "installed": {
    "client_id": "xxx.apps.googleusercontent.com",
    "client_secret": "xxx",
    "refresh_token": "1//xxx"
  }
}
```

### 3. Error Handling

- Catch Google API errors (401, 403, 404, 500, etc.)
- Return `None` or raise `GmailError` on failure
- Log all API calls (method, endpoint, response status)
- Include original Google error message in exception

### 4. Response Parsing

- Gmail API returns nested JSON — extract key fields
- Labels: Return `{"id": "Label_123", "name": "Inbox"}`
- Messages: Return `{"id": "msg_id", "headers": {...}, "snippet": "...", "payload": {...}}`
- Unread count: Parse from `message.getLabelIds()` for UNREAD label

### 5. Special Features

**Label Count Aggregation:**
Implement `get_all_label_counts()` to return:
```python
{
    "Inbox": {"total": 42, "unread": 5},
    "Procurement": {"total": 18, "unread": 2},
    "Vendors": {"total": 103, "unread": 0},
    "Clients": {"total": 287, "unread": 12},
    "Financial": {"total": 15, "unread": 1},
    "Tax": {"total": 8, "unread": 0},
    "Spam": {"total": 1240, "unread": 450}
}
```

**Search Support:**
Support Gmail search syntax:
- `from:sender@example.com` — emails from specific sender
- `subject:keyword` — keyword in subject
- `label:Inbox` — emails in specific label
- `is:unread` — unread emails
- Combinations: `from:client@example.com is:unread`

### 6. Testing

- Create `tests/test_gmail_client.py`
- Use mock Google API responses (do NOT hit production API)
- Test: get_labels, get_label_count, get_messages, search_messages
- Test error cases: expired token, invalid label, API failure
- Test token refresh: verify refreshed token saved to file

### 7. Documentation

- Docstrings for all public methods
- Example code in docstrings
- Type hints (Python 3.8+)

### 8. Output Format

Build as a Python package:
```
gmail-client/
├── gmail_client/
│   ├── __init__.py (exports GmailClient)
│   ├── client.py (main class)
│   ├── auth.py (authentication & token refresh)
│   ├── errors.py (GmailError exception)
│   └── constants.py (scopes, API endpoints, etc.)
├── tests/
│   ├── __init__.py
│   └── test_gmail_client.py
├── setup.py (pip package metadata)
├── requirements.txt (google-auth-oauthlib, google-auth-httplib2, google-api-python-client)
└── README.md (already provided)
```

---

## KNOWN API BEHAVIOR

**Gmail API Label IDs:**
| Label | ID |
|-------|-----|
| INBOX | `INBOX` |
| Drafts | `DRAFT` |
| Sent Mail | `SENT` |
| Starred | `STARRED` |
| Spam | `SPAM` |
| Trash | `TRASH` |
| Unread | `UNREAD` |
| Custom labels | `Label_xxx` (query labels API for ID) |

**Message Snippet:**
- First ~100 characters of message body
- HTML stripped
- Perfect for preview in briefing

**Unread Status:**
- Accessed via message label IDs
- If message has `UNREAD` label → it's unread
- Count unread = number of messages with UNREAD label

**Rate Limiting:**
- Gmail API: 250 quota units/second
- Label list: 1 unit
- Message get: 5 units
- Implement exponential backoff on 429

---

## EXAMPLE USAGE (Final Product Should Support)

```python
from gmail_client import GmailClient

# Initialize with token file
client = GmailClient(token_file_path="/path/to/google_tokens.json")

# Get all label counts
counts = client.get_all_label_counts()
print(f"Inbox: {counts['Inbox']['total']} total, {counts['Inbox']['unread']} unread")

# Search for unread emails from clients
messages = client.search_messages("from:client@example.com is:unread")
print(f"Found {len(messages)} unread client emails")

# Get unread count across all labels
unread = client.get_unread_count()
print(f"Total unread: {unread}")

# Get specific label count
inbox_count = client.get_label_count("INBOX")
print(f"Inbox: {inbox_count['total']} total, {inbox_count['unread']} unread")

# Get recent messages from Inbox
messages = client.get_messages("INBOX", max_results=10)
for msg in messages:
    print(f"From: {msg['from']}, Subject: {msg['subject']}")
```

---

## DELIVERABLES

1. ✅ gmail_client/ package (Python 3.8+)
2. ✅ Full docstrings + type hints
3. ✅ Error handling with custom exceptions
4. ✅ Token refresh logic (auto-detects expiry)
5. ✅ Unit tests (mocked, no real API calls)
6. ✅ setup.py for pip install
7. ✅ This prompt + API_REFERENCE.md + EXAMPLES.md included in repo

---

## ACCEPTANCE CRITERIA

- [ ] `from gmail_client import GmailClient` works
- [ ] Can initialize with token_file_path
- [ ] `get_all_label_counts()` returns dict with label stats
- [ ] `search_messages()` works with Gmail syntax
- [ ] `get_unread_count()` returns integer
- [ ] Token refresh works (detects expiry, refreshes, saves)
- [ ] All methods have docstrings
- [ ] Tests pass (pytest)
- [ ] setup.py allows `pip install .`
- [ ] No hardcoded credentials

---

**Build Instructions:**
1. Create package structure above
2. Implement client.py with all methods
3. Implement auth.py for token management & refresh
4. Write tests in tests/test_gmail_client.py
5. Run `pytest tests/` — all pass
6. Test manually with example code above
7. Commit and push to GitHub

When ready, reply "Build complete" and I'll review the code.
