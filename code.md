```

#include "raylib.h"
#include <math.h>

#define SCREEN_WIDTH 800
#define SCREEN_HEIGHT 600

#define BRICK_ROWS 5
#define BRICK_COLS 10

#define BRICK_WIDTH 70
#define BRICK_HEIGHT 25

// 게임 초기화 함수
void ResetGame(
    Vector2* ball,
    Vector2* ballSpeed,
    Rectangle* paddle,
    bool* bricks,
    int* score,
    bool* gameOver,
    bool* gameClear
)
{
    // 공 위치 초기화
    ball->x = 400;
    ball->y = 510;

    // 공 속도 초기화
    ballSpeed->x = 4.0f;
    ballSpeed->y = -4.0f;

    // 패들 초기화
    paddle->x = 350;
    paddle->y = 540;
    paddle->width = 100;
    paddle->height = 15;

    // 모든 벽돌 다시 생성
    for (int row = 0; row < BRICK_ROWS; row++)
    {
        for (int col = 0; col < BRICK_COLS; col++)
        {
            bricks[row * BRICK_COLS + col] = true;
        }
    }

    // 점수 초기화
    *score = 0;

    // 게임 상태 초기화
    *gameOver = false;
    *gameClear = false;
}

int main(void)
{
    InitWindow(
        SCREEN_WIDTH,
        SCREEN_HEIGHT,
        "Rainbow Brick Breaker"
    );

    SetTargetFPS(60);

    // -------------------------
    // 게임 변수
    // -------------------------

    Rectangle paddle = {
        350, 540, 100, 15
    };

    Vector2 ball = {
        400, 510
    };

    Vector2 ballSpeed = {
        4.0f, -4.0f
    };

    float ballRadius = 10.0f;
    float paddleSpeed = 6.0f;

    // 벽돌 배열
    bool bricks[BRICK_ROWS * BRICK_COLS];

    // 점수
    int score = 0;

    // 게임 상태
    bool gameOver = false;
    bool gameClear = false;

    // 무지개 색상
    Color rainbow[BRICK_ROWS] = {
        RED,
        ORANGE,
        YELLOW,
        GREEN,
        BLUE
    };

    // 벽돌 초기화
    for (int i = 0; i < BRICK_ROWS * BRICK_COLS; i++)
    {
        bricks[i] = true;
    }

    // -------------------------
    // 게임 반복 실행
    // -------------------------

    while (!WindowShouldClose())
    {
        // ESC 키로 종료
        if (IsKeyPressed(KEY_ESCAPE))
        {
            break;
        }

        // -------------------------
        // 게임 오버 또는 클리어
        // -------------------------

        if (gameOver || gameClear)
        {
            // R 키로 재시작
            if (IsKeyPressed(KEY_R))
            {
                ResetGame(
                    &ball,
                    &ballSpeed,
                    &paddle,
                    bricks,
                    &score,
                    &gameOver,
                    &gameClear
                );
            }
        }

        // -------------------------
        // 게임 진행 중
        // -------------------------

        else
        {
            // 1. 패들 이동

            if (IsKeyDown(KEY_LEFT))
            {
                paddle.x -= paddleSpeed;
            }

            if (IsKeyDown(KEY_RIGHT))
            {
                paddle.x += paddleSpeed;
            }

            // 패들 화면 범위 제한

            if (paddle.x < 0)
            {
                paddle.x = 0;
            }

            if (paddle.x + paddle.width > SCREEN_WIDTH)
            {
                paddle.x = SCREEN_WIDTH - paddle.width;
            }

            // 2. 공 이동

            Vector2 previousBall = ball;

            ball.x += ballSpeed.x;
            ball.y += ballSpeed.y;

            // 3. 왼쪽 벽 충돌

            if (ball.x - ballRadius <= 0)
            {
                ball.x = ballRadius;
                ballSpeed.x = fabsf(ballSpeed.x);
            }

            // 4. 오른쪽 벽 충돌

            if (ball.x + ballRadius >= SCREEN_WIDTH)
            {
                ball.x = SCREEN_WIDTH - ballRadius;
                ballSpeed.x = -fabsf(ballSpeed.x);
            }

            // 5. 위쪽 벽 충돌

            if (ball.y - ballRadius <= 0)
            {
                ball.y = ballRadius;
                ballSpeed.y = fabsf(ballSpeed.y);
            }

            // 6. 패들과 공의 충돌

            if (ballSpeed.y > 0 &&
                CheckCollisionCircleRec(
                    ball,
                    ballRadius,
                    paddle
                ))
            {
                ball.y = paddle.y - ballRadius;

                ballSpeed.y = -fabsf(ballSpeed.y);

                float hitPosition =
                    (ball.x - (paddle.x + paddle.width / 2))
                    / (paddle.width / 2);

                ballSpeed.x = hitPosition * 5.0f;
            }

            // -------------------------
            // 7. 벽돌 충돌
            // -------------------------

            int remainingBricks = 0;

            for (int row = 0; row < BRICK_ROWS; row++)
            {
                for (int col = 0; col < BRICK_COLS; col++)
                {
                    int index = row * BRICK_COLS + col;

                    // 벽돌이 존재하는 경우만 검사
                    if (bricks[index])
                    {
                        int x = 25 + col * 75;
                        int y = 90 + row * 35;

                        Rectangle brick = {
                            x,
                            y,
                            BRICK_WIDTH,
                            BRICK_HEIGHT
                        };

                        // 공과 벽돌 충돌 검사
                        if (CheckCollisionCircleRec(
                            ball,
                            ballRadius,
                            brick
                        ))
                        {
                            // 벽돌 제거
                            bricks[index] = false;

                            // 점수 10점 추가
                            score += 10;

                            // 충돌 방향 판정
                            if (previousBall.y + ballRadius <= brick.y ||
                                previousBall.y - ballRadius >=
                                brick.y + brick.height)
                            {
                                ballSpeed.y *= -1;

                                // 공 위치 보정
                                if (ballSpeed.y < 0)
                                {
                                    ball.y = brick.y - ballRadius;
                                }
                                else
                                {
                                    ball.y = brick.y +
                                        brick.height + ballRadius;
                                }
                            }
                            else
                            {
                                ballSpeed.x *= -1;

                                // 공 위치 보정
                                if (ballSpeed.x > 0)
                                {
                                    ball.x = brick.x +
                                        brick.width + ballRadius;
                                }
                                else
                                {
                                    ball.x = brick.x - ballRadius;
                                }
                            }

                            // 한 번에 하나의 벽돌만 제거
                            break;
                        }
                    }
                }
            }

            // -------------------------
            // 8. 남은 벽돌 개수 확인
            // -------------------------

            for (int i = 0; i < BRICK_ROWS * BRICK_COLS; i++)
            {
                if (bricks[i])
                {
                    remainingBricks++;
                }
            }

            // 모든 벽돌 제거 시 게임 클리어
            if (remainingBricks == 0)
            {
                gameClear = true;
            }

            // -------------------------
            // 9. 바닥 충돌
            // -------------------------

            if (ball.y + ballRadius >= SCREEN_HEIGHT)
            {
                gameOver = true;
            }
        }

        // -------------------------
        // 화면 그리기
        // -------------------------

        BeginDrawing();

        ClearBackground(BLACK);

        // 제목
        DrawText(
            "RAINBOW BRICK BREAKER",
            210, 20, 25, WHITE
        );

        // 점수 표시
        DrawText(
            TextFormat("SCORE : %d", score),
            20, 20, 25, YELLOW
        );

        // 벽돌 그리기
        for (int row = 0; row < BRICK_ROWS; row++)
        {
            for (int col = 0; col < BRICK_COLS; col++)
            {
                int index = row * BRICK_COLS + col;

                // 존재하는 벽돌만 그리기
                if (bricks[index])
                {
                    int x = 25 + col * 75;
                    int y = 90 + row * 35;

                    DrawRectangle(
                        x,
                        y,
                        BRICK_WIDTH,
                        BRICK_HEIGHT,
                        rainbow[row]
                    );

                    DrawRectangleLines(
                        x,
                        y,
                        BRICK_WIDTH,
                        BRICK_HEIGHT,
                        WHITE
                    );
                }
            }
        }

        // 패들 그리기
        DrawRectangleRec(paddle, SKYBLUE);

        // 공 그리기
        DrawCircleV(ball, ballRadius, WHITE);

        // 조작 방법
        DrawText(
            "LEFT / RIGHT : MOVE",
            300, 580, 15, LIGHTGRAY
        );

        // -------------------------
        // 게임 오버 화면
        // -------------------------

        if (gameOver)
        {
            DrawRectangle(
                0, 0,
                SCREEN_WIDTH,
                SCREEN_HEIGHT,
                Fade(BLACK, 0.75f)
            );

            DrawText(
                "GAME OVER",
                285, 220, 50, RED
            );

            DrawText(
                TextFormat("FINAL SCORE : %d", score),
                300, 290, 25, WHITE
            );

            DrawText(
                "PRESS R TO RESTART",
                275, 350, 25, WHITE
            );

            DrawText(
                "PRESS ESC TO QUIT",
                290, 400, 20, LIGHTGRAY
            );
        }

        // -------------------------
        // 게임 클리어 화면
        // -------------------------

        if (gameClear)
        {
            DrawRectangle(
                0, 0,
                SCREEN_WIDTH,
                SCREEN_HEIGHT,
                Fade(BLACK, 0.75f)
            );

            DrawText(
                "GAME CLEAR!",
                260, 220, 50, GREEN
            );

            DrawText(
                TextFormat("FINAL SCORE : %d", score),
                300, 290, 25, YELLOW
            );

            DrawText(
                "CONGRATULATIONS!",
                275, 340, 25, WHITE
            );

            DrawText(
                "PRESS R TO RESTART",
                275, 390, 20, LIGHTGRAY
            );

            DrawText(
                "PRESS ESC TO QUIT",
                290, 430, 20, LIGHTGRAY
            );
        }

        EndDrawing();
    }

    // 게임 종료
    CloseWindow();

    return 0;
}

```
