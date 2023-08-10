# 1. Create APP 

https://api.slack.com/apps 에 접속하여 **Slack App**을 생성한다.

![image](https://github.com/OIDC2023-SilverLining/monibot/assets/85832018/32ce6ce8-c562-41af-a37e-e138e91af162)

[ **Create New App** ] 버튼을 누른 후 [ **From Scratch** ] 버튼을 누르고, **App Name**과 추가할 **WorkSpace**를 지정한다.

# 2. Generate App Token

![image](https://github.com/OIDC2023-SilverLining/monibot/assets/85832018/4e14ea74-8f31-4a81-a371-d2e412eb5c9c)

해당 앱으로 이동 후, [ **Basic Information** ] 탭에서 **App-Level Tokens**을 발급받는다.(권한 설정 필요)

발급받은 **App-Token key**와 App의 **Signing Secret**은 서버와 통신하기 위해 별도로 기록해 둔다

# 3. Add Slash Command

/alert 등과 같이 각 기능별로 입력할 커맨드를 지정해야 한다. 왼쪽 탭에서 [ **Slash Commands** ]로 이동한 뒤, **Create new command**를 누른다.

![image](https://github.com/OIDC2023-SilverLining/monibot/assets/85832018/256b462d-e7fa-4183-8649-d5db6af3c411)

위의 그림과 같은 화면이 나오면, 등록할 command 명을 입력하고, **실제 서버 URL**(Request URL/slack/question)을 입력한다. (해당 URL과 Slack App이 통신을 할 수 있게 된다.)

# 4. Incoming Webhooks

![image](https://github.com/OIDC2023-SilverLining/monibot/assets/85832018/638d9bc4-f223-41f7-b587-cbd15a8f65b3)

Alert 기능을 이용하기 위해선, 서버에서 Slack App으로 메시지를 보내야 한다. 이를 위해 **Slack Webhook**을 활용해야 한다.

 이를 위해 왼쪽 탭에 [ **Incoming Webhooks** ]를 눌러 이동한 후, toggle을 On으로 활성화 한 뒤, **Add New Webhook to Workspace** 버튼을 눌러 알림을 받고자 하는 workspace에 해당 webhook을 추가한다. 추가된 **Webhook URL**을 별도로 기록해 둔다.