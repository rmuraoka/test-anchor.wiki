# これは何？ / What is this?
本ページでは、Readmeの"[Installation](https://github.com/rmuraoka/test-anchor?tab=readme-ov-file#installation)"にある、"4.Run the following command to start the application"実施後にUIからログインするまでの手順を扱います。

This page covers the steps up to login from the UI after executing "4. Run the following command to start the application" in the "Installation" section of the readme.

## 前提 / Preparation
"Environment Variables Setup"記載の`INITIAL_USER_EMAIL`と`MAIL_USERNAME`は揃えてください。
test-ancherではMailHogを利用しています。初期パスワード等の通知は実際のメールボックスには送られず、MailHog画面から確認できます。(下記手順2.を参照)

The `INITIAL_USER_EMAIL` and `MAIL_USERNAME` in the "Environment Variables Setup" should be aligned.
test-ancher uses MailHog. Notifications of initial passwords, etc. are not sent to your actual mailbox, but can be confirmed from the MailHog screen. (See the procedure 2. below)

## 手順 / Procedure
1. "4.Run the following command to start the application" 実行後、envファイルで設定した、`FRONTEND_ORIGIN`のURLからtest-ancherのUIを確認できます。   
"4.Run the following command to start the application" After execution, you can check the UI of test-ancher from the URL of `FRONTEND_ORIGIN` set in the env file.
![login page](https://github.com/rmuraoka/test-anchor/assets/96908189/080bfd5f-f286-4291-8b59-ce056e56d779)

2. MailHog画面は`http://localhost:8025/`から確認できます。MailHogにinvitationメールが届いており、test-ancherの初期ログインパスワードが記載されています。   
The MailHog screen can be found at `http://localhost:8025/`. An invitation email has been sent to MailHog, containing the initial login password for test-ancher.
![MailHog page](https://github.com/rmuraoka/test-anchor/assets/96908189/ee445686-1f8c-43c7-b27e-870c2d313fb2)


3. 1.にて開いたtest-ancherのログイン画面から、`INITIAL_USER_EMAIL`と2.で確認したpasswordを入力すればログインできます。   
From the test-ancher login screen opened in step 1, enter `INITIAL_USER_EMAIL` and the password confirmed in step 2 to login.

4. 初期パスワードは画面右上部のギアアイコン → "[Change Password](http://localhost:3000/settings/password)"から変更できます。   
The initial password can be changed by clicking on the gear icon in the upper right corner of the screen → "[Change Password](http://localhost:3000/settings/password)".
![Password page](https://github.com/rmuraoka/test-anchor/assets/96908189/9a234047-9ac0-4d06-9b2b-4d5edf84381e)

