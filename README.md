# Git Commands - Tổng hợp phỏng vấn

---

## 1. Cơ bản (Basic)

### `git init` vs `git clone`
```bash
git init          # Khởi tạo repo mới từ thư mục hiện tại
git clone <url>   # Sao chép repo từ remote về local
```

### `git add` vs `git commit`
```bash
git add .                    # Đưa tất cả thay đổi vào staging area
git add file.txt             # Đưa file cụ thể vào staging
git commit -m "feat: login"  # Lưu snapshot từ staging vào history
```
> **Staging area** = vùng trung gian giữa working dir và git history

---

## 2. Branch

### Tạo và chuyển branch
```bash
git branch feature/login        # Tạo branch
git checkout feature/login      # Chuyển sang branch
git checkout -b feature/login   # Tạo + chuyển (shortcut)
git switch -c feature/login     # Cách mới (Git 2.23+)
```

### Xóa branch
```bash
git branch -d feature/login   # Xóa nếu đã merge
git branch -D feature/login   # Xóa bắt buộc (chưa merge cũng xóa)
```

---

## 3. Merge vs Rebase (hay hỏi nhất!)

### `git merge`
```bash
git checkout main
git merge feature/login
```
- Tạo **merge commit** mới, giữ nguyên lịch sử
- History trông như nhánh cây (non-linear)

### `git rebase`
```bash
git checkout feature/login
git rebase main
```
- **Di chuyển** toàn bộ commits của branch lên đầu main
- History tuyến tính, sạch hơn
- **Không dùng rebase trên branch public/shared!**

```
Merge:    A---B---C (main)
               \     \
                D---E---M (merge commit)

Rebase:   A---B---C---D'---E' (linear)
```

---

## 4. Reset vs Revert vs Restore (dễ nhầm!)

### `git reset`
```bash
git reset --soft HEAD~1   # Xóa commit, giữ changes trong staging
git reset --mixed HEAD~1  # Xóa commit, giữ changes trong working dir (default)
git reset --hard HEAD~1   # Xóa commit + xóa luôn changes (nguy hiểm!)
```

### `git revert`
```bash
git revert HEAD           # Tạo commit mới để "hoàn tác" commit trước
```
> **Dùng revert** khi đã push lên remote (an toàn), dùng **reset** khi còn local

### `git restore`
```bash
git restore file.txt          # Hoàn tác thay đổi trong working dir
git restore --staged file.txt # Bỏ file ra khỏi staging
```

---

## 5. Stash

```bash
git stash           # Lưu tạm thay đổi chưa commit
git stash pop       # Lấy lại thay đổi đã stash (xóa khỏi stash)
git stash apply     # Lấy lại nhưng giữ trong stash
git stash list      # Xem danh sách stash
git stash drop      # Xóa stash
```

**Ví dụ thực tế:**
> Đang làm feature, có bug urgent cần fix ngay → `git stash` → fix bug → commit → `git stash pop`

---

## 6. Remote

```bash
git remote -v                        # Xem danh sách remote
git remote add origin <url>          # Thêm remote
git fetch origin                     # Tải về nhưng KHÔNG merge
git pull origin main                 # fetch + merge
git push origin feature/login        # Đẩy branch lên remote
git push -u origin feature/login     # Push + set upstream
git push --force-with-lease          # Force push an toàn hơn --force
```

---

## 7. Log & Diff

```bash
git log --oneline --graph --all   # Xem lịch sử dạng graph ngắn gọn
git diff                          # So sánh working dir vs staging
git diff --staged                 # So sánh staging vs last commit
git diff main..feature/login      # So sánh 2 branch
git blame file.txt                # Xem ai thay đổi từng dòng
```

---

## 8. Cherry-pick

```bash
git cherry-pick <commit-hash>   # Lấy 1 commit cụ thể từ branch khác
```

**Ví dụ:** Branch `hotfix` có commit fix bug, muốn apply lên `develop` mà không merge cả branch

---

## 9. Tag

```bash
git tag v1.0.0                          # Tạo lightweight tag
git tag -a v1.0.0 -m "Release v1.0.0"  # Annotated tag
git push origin v1.0.0                  # Push tag lên remote
git push origin --tags                  # Push tất cả tags
```

---

## 10. Các câu hỏi hay gặp

| Câu hỏi | Trả lời ngắn |
|---|---|
| **merge vs rebase?** | merge giữ history, rebase làm sạch history |
| **reset --soft/mixed/hard?** | khác nhau ở chỗ changes còn lại ở đâu |
| **fetch vs pull?** | fetch chỉ tải, pull = fetch + merge |
| **revert vs reset?** | revert an toàn cho shared branch, reset chỉ dùng local |
| **HEAD là gì?** | con trỏ đến commit hiện tại đang checkout |
| **fast-forward merge?** | khi không có commit mới ở target branch, git chỉ dịch con trỏ |

---

## 11. Git Flow cơ bản

```
main        ← production code
develop     ← tích hợp features
feature/*   ← phát triển tính năng mới
hotfix/*    ← fix bug trực tiếp trên production
release/*   ← chuẩn bị release
```
