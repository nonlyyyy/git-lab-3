## Варіант журнал, варіант, прізвище

Номер у журналі: ___, варіант 6, Черкасов.

## 1. stash list

```
stash@{0}: On lab3/variant-6-cherkasov: чернетка статусу v6 (36)
```
Зміни разом із новим файлом (-u) тимчасово сховані, після pop вони повернулися.

## 2. cherry-pick

```
C:\Users\cherk\git-labs\git-lab-3>git log --oneline -1 feature/pick-6
4c26848 (feature/pick-6) Оновити статус роботи

C:\Users\cherk\git-labs\git-lab-3>git log --oneline -1
9f205ed (HEAD -> lab3/variant-6-cherkasov) Оновити статус роботи

(36)
```
Хеші різні, бо cherry-pick створює новий коміт з іншим батьком і часом.

## 3. reflog

```
C:\Users\cherk\git-labs\git-lab-3>git commit --amend -m "Уточнити статус, варіант 6"
[lab3/variant-6-cherkasov 7fd3aa0] Уточнити статус, варіант 6
 Date: Sat Dec 26 17:28:44 2026 +0200
 1 file changed, 4 insertions(+)

C:\Users\cherk\git-labs\git-lab-3>git reflog -5
7fd3aa0 (HEAD -> lab3/variant-6-cherkasov) HEAD@{0}: commit (amend): Уточнити статус, варіант 6
9f205ed HEAD@{1}: cherry-pick: Оновити статус роботи
8a342b2 HEAD@{2}: commit: Додати draft-v6.txt
dccb423 HEAD@{3}: checkout: moving from feature/pick-6 to lab3/variant-6-cherkasov
4c26848 (feature/pick-6) HEAD@{4}: commit: Оновити статус роботи (36)
```
amend замінив коміт новим, старий хеш залишився в reflog.

## 4. revert

```
C:\Users\cherk\git-labs\git-lab-3>git log --oneline -4
ea5e2f9 (HEAD -> lab3/variant-6-cherkasov, origin/lab3/variant-6-cherkasov) Revert "Зіпсувати рядок"
48ad650 Зіпсувати рядок
7fd3aa0 Уточнити статус, варіант 6
8a342b2 Додати draft-v6.txt

(36)
```
Помилку скасовано новим комітом, історію не переписано.

## 5. тег

```
C:\Users\cherk\git-labs\git-lab-3>git show v0.1-cherkasov
tag v0.1-cherkasov
Tagger: Черкасов Михайло <cherkasov.misha07@gmail.com>
Date:   Sat Dec 26 17:42:37 2026 +0200
(36)
```
Це анотований тег, тому в ньому є автор і повідомлення.

## 6. rebase -i

```
C:\Users\cherk\git-labs\git-lab-3>git rebase -i HEAD~2
hint: Waiting for your editor to close the file... unix2dos: converting file C:/Users/cherk/git-labs/git-lab-3/.git/rebase-merge/git-rebase-todo to DOS format...
dos2unix: converting file C:/Users/cherk/git-labs/git-lab-3/.git/rebase-merge/git-rebase-todo to Unix format...
hint: Waiting for your editor to close the file... unix2dos: converting file C:/Users/cherk/git-labs/git-lab-3/.git/COMMIT_EDITMSG to DOS format...
dos2unix: converting file C:/Users/cherk/git-labs/git-lab-3/.git/COMMIT_EDITMSG to Unix format...
[detached HEAD ff2d00a] Оновити статус роботи
 Date: Sat Dec 26 17:46:22 2026 +0200
 1 file changed, 4 insertions(+)
Successfully rebased and updated refs/heads/lab3/variant-6-cherkasov.
Оновити статус роботи
(36)
```
Два чернеткові коміти об'єднано в один.

## 7. blame

```
039979e (Черкасов Михайло 2026-12-26 16:54:09 +0200 1) \# Статус роботи
```
Видно, який коміт і хто змінив цей рядок.

## 8. fork

origin — мій fork, upstream — оригінал. Виконую git fetch upstream, пушу в origin, а PR відкриваю в upstream/main.
