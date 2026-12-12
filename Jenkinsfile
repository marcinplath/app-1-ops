pipeline {
    agent any

    stages {
        stage('Gracze online') {
            steps {
                sh '''
                    set -e
                    appid=730
                    dane=$(curl -fsSL --max-time 20 "https://api.steampowered.com/ISteamUserStats/GetNumberOfCurrentPlayers/v1/?appid=$appid")
                    gracze=$(echo "$dane" | grep -o '"player_count":[0-9]*' | cut -d':' -f2)
                    echo "Steam $appid | gracze teraz: $gracze"
                '''
            }
        }
    }
}
