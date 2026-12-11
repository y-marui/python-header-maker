---
description: File-level dependency map of python-header-maker: the recording format (imports, used-by, exports per file) and a placeholder map to fill in after the first code exploration. Read it to find what depends on a file, and update it when it is missing or stale.
read_when: locating which files import or call a module, or after exploring the code
---

# File Map

ファイルレベルの依存関係を記録するドキュメント。初回コード探索後に追記していく。

## How to Record

各ファイルについて、主要な import 元・呼び出し元・呼び出し先を記録する。

```
src/project_name/
  __init__.py
    - exports: (公開シンボル)

  module_a.py
    - imports: module_b, module_c
    - used by: module_x
```

## File Dependency Map

<!-- 初回探索後にここへ追記する -->

```
src/project_name/
  __init__.py
    - (未記入)
```
