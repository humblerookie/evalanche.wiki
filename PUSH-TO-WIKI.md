# How to Push to GitHub Wiki

The wiki pages are ready! Here's how to push them to https://github.com/humblerookie/evalanche/wiki

---

## Option 1: Automatic Push (Recommended)

### Step 1: Create GitHub Token

1. Go to: https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Select scopes:
   - ✅ `repo` (Full control of private repositories)
   - ✅ `wiki` (Update wiki)
4. Click "Generate token"
5. Copy the token (starts with `ghp_...`)

### Step 2: Export Token

```bash
export GITHUB_TOKEN=ghp_your_token_here
```

### Step 3: Run Push Script

```bash
cd /home/ubuntu/.openclaw/workspace/evalanche-wiki-prep
bash push-wiki.sh
```

---

## Option 2: Manual Push

### Step 1: Clone Wiki

```bash
cd /home/ubuntu/.openclaw/workspace
git clone https://github.com/humblerookie/evalanche.wiki.git
```

### Step 2: Copy Pages

```bash
cp evalanche-wiki-prep/*.md evalanche.wiki/
cd evalanche.wiki
```

### Step 3: Commit and Push

```bash
git add *.md
git commit -m "Add comprehensive documentation"
git push
```

---

## Wiki Pages Created

✅ **Home.md** - Landing page with overview  
✅ **Getting-Started.md** - Installation and quick start  
✅ **Architecture.md** - System design and components  
✅ **Solutions.md** - How we solve evaluator failure modes  
✅ **API-Reference.md** - Complete API documentation  
✅ **Examples.md** - Usage patterns and recipes  

---

## After Pushing

Your wiki will be available at:
https://github.com/humblerookie/evalanche/wiki

---

## Troubleshooting

### "Authentication failed"

Make sure your GitHub token has `repo` and `wiki` permissions.

### "Wiki does not exist"

Create the wiki first:
1. Go to https://github.com/humblerookie/evalanche
2. Click "Wiki" tab
3. Click "Create the first page"
4. Save any content
5. Then run the push script

### "Permission denied"

Ensure you're the repository owner or have push access.
