---
name: Bug Report / バグ報告
about: Report a software bug with reproduction steps / 問題の報告と再現手順
title: '[Bug]: '
labels: bug
---

## Description / 概要
Example: The "Save" button does not respond when the form is incomplete.
例: フォームが未入力の際、「保存」ボタンが反応しません。

## Preliminary Investigation / 事前調査
- [ ] I have searched for existing issues. / 既存のIssueを確認しました。
- [ ] I have confirmed this occurs on the latest version. / 最新バージョンでの再現を確認しました。
- [ ] I have checked the logs for error messages. / ログやコンソールにエラーが出ていないか確認しました。

## Steps to Reproduce / 再現手順
1. Open the 'Project Settings' page.
2. Leave the 'Project Name' field empty.
3. Click the 'Save' button.
4. Observe that no error message is displayed.

## Expected Behavior / 期待される挙動
Example: An error message "Project Name is required" should appear.
例: 「プロジェクト名は必須です」というエラーメッセージが表示されるべきです。

## Actual Behavior / 実際の挙動
Example: Nothing happens, and there are no errors in the console.
例: 何も反応せず、コンソールにもエラーは表示されません。

## Environment / 実行環境
- OS: (e.g. Windows 11 / macOS 14)
- Version: (e.g. v1.2.3 / commit hash)
- Browser/Runtime: (e.g. Chrome 123 / Node v20)

## Additional Context / 補足情報