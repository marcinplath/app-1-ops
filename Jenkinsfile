pipeline {
    agent any

    parameters {
        choice(
            name: 'APP_ID',
            choices: [
                '730',      // Counter-Strike 2 (zwraca 0 przez blokadę Valve)
                '570',      // Dota 2
                '440',      // Team Fortress 2
                '271590',   // Grand Theft Auto V
                '1086940'   // Baldur's Gate 3
            ],
            description: 'Wybierz AppID gry ze Steam do sprawdzenia'
        )
    }

    environment {
        STEAM_API_BASE = 'https://api.steampowered.com'
        STORE_API_BASE = 'https://store.steampowered.com/api'
    }

    stages {
        stage('Pobierz informacje o grze') {
            steps {
                script {
                    // Pobranie nazwy gry ze sklepu Steam przy użyciu wbudowanego w macOS Pythona 3
                    env.GAME_NAME = sh(
                        script: """
                            curl -fsSL "${STORE_API_BASE}/appdetails?appids=${params.APP_ID}" | \
                            python3 -c "import sys, json; data = json.load(sys.stdin); print(data['${params.APP_ID}']['data']['name'])"
                        """,
                        returnStdout: true
                    ).trim()
                }
                echo "Wybrana gra: ${env.GAME_NAME} (AppID: ${params.APP_ID})"
            }
        }

        stage('Sprawdź graczy online') {
            steps {
                script {
                    env.PLAYER_COUNT = sh(
                        script: """
                            curl -fsSL --max-time 20 "${STEAM_API_BASE}/ISteamUserStats/GetNumberOfCurrentPlayers/v1/?appid=${params.APP_ID}" | \
                            python3 -c "import sys, json; print(json.load(sys.stdin)['response']['player_count'])"
                        """,
                        returnStdout: true
                    ).trim()
                }
                echo "Aktualna liczba graczy w ${env.GAME_NAME}: ${env.PLAYER_COUNT}"
            }
        }

        stage('Walidacja wyniku') {
            steps {
                script {
                    if (env.PLAYER_COUNT.toInteger() == 0) {
                        echo "UWAGA: API zwróciło 0 graczy (częste dla gier Valve z zablokowanymi statystykami)."
                        currentBuild.result = 'UNSTABLE'
                    } else {
                        echo "Status OK: aktywna baza graczy potwierdzona."
                    }
                }
            }
        }
    }

    post {
        always {
            echo "Zakończono sprawdzanie dla: ${env.GAME_NAME ?: params.APP_ID}"
        }
    }
}
