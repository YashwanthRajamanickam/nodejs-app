
pipeline {
    agent any

    tools {
        nodejs 'NodeJS 22.18.0'
    }

    environment {
        REMOTE_HOST = '15.206.116.35' // Replace with your server's IP or hostname
        REMOTE_USER = 'ec2-user'
        REMOTE_PATH = '/home/ec2-user/nodejs-app'
        //SSH_CREDENTIALS = 'NodeServerSSHKey'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Transfer to Remote Server') {
            steps {
                sshagent(['Nginx']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no  $REMOTE_USER@$REMOTE_HOST "mkdir -p $REMOTE_PATH"
                        rsync -avz --exclude=node_modules --exclude=.git ./ $REMOTE_USER@$REMOTE_HOST:$REMOTE_PATH/
                    '''
                }
            }
        }

        stage('Install & Deploy using Local PM2') {
            steps {
                sshagent(['Nginx']) {
                    sh '''
                        ssh $REMOTE_USER@$REMOTE_HOST "
                            cd $REMOTE_PATH &&
                            npm install &&
                            npx pm2 start app.js --name my-app --update-env || npx pm2 restart my-app
                        "
                    '''
                }
            }
        }
    }
}