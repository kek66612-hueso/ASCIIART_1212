#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <windows.h>
#include <conio.h>
#include <io.h>

using namespace std;

void clearConsole() {
    system("cls");
}

void setCursorPosition(int x, int y) {
    COORD coord;
    coord.X = x;
    coord.Y = y;
    SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), coord);
}

void hideCursor() {
    CONSOLE_CURSOR_INFO cursorInfo;
    cursorInfo.dwSize = 1;
    cursorInfo.bVisible = FALSE;
    SetConsoleCursorInfo(GetStdHandle(STD_OUTPUT_HANDLE), &cursorInfo);
}

void showCursor() {
    CONSOLE_CURSOR_INFO cursorInfo;
    cursorInfo.dwSize = 1;
    cursorInfo.bVisible = TRUE;
    SetConsoleCursorInfo(GetStdHandle(STD_OUTPUT_HANDLE), &cursorInfo);
}

vector<string> getAnimationFiles() {
    vector<string> animationFiles;

    struct _finddata_t fileinfo;
    intptr_t handle = _findfirst("animation*.txt", &fileinfo);

    if (handle != -1) {
        do {
            animationFiles.push_back(fileinfo.name);
        } while (_findnext(handle, &fileinfo) == 0);
        _findclose(handle);
    }

    return animationFiles;
}

void displayMenu(const vector<string>& animationFiles) {
    clearConsole();
    cout << "=== ВЫБОР АНИМАЦИИ ===" << endl << endl;

    for (size_t i = 0; i < animationFiles.size(); i++) {
        cout << i + 1 << ". " << animationFiles[i] << endl;
    }

    cout << animationFiles.size() + 1 << ". Выход" << endl;
    cout << endl << "Выберите пункт меню: ";
}

vector<string> readAnimationFrames(const string& filename) {
    vector<string> frames;
    ifstream file(filename);

    if (!file.is_open()) {
        return frames;
    }

    string frame;
    string line;

    while (getline(file, line)) {
        if (line == "FRAME") {
            if (!frame.empty()) {
                frames.push_back(frame);
                frame.clear();
            }
        }
        else {
            frame += line + "\n";
        }
    }

    if (!frame.empty()) {
        frames.push_back(frame);
    }

    file.close();
    return frames;
}

int selectFPS() {
    clearConsole();
    cout << "=== ВЫБОР СКОРОСТИ АНИМАЦИИ ===" << endl << endl;
    cout << "1. Медленно (5 FPS)" << endl;
    cout << "2. Нормально (10 FPS)" << endl;
    cout << "3. Быстро (20 FPS)" << endl;
    cout << "4. Очень быстро (30 FPS)" << endl;
    cout << "5. Ввести свое значение FPS" << endl;
    cout << endl << "Выберите скорость: ";

    int choice;
    cin >> choice;

    switch (choice) {
    case 1: return 5;
    case 2: return 10;
    case 3: return 20;
    case 4: return 30;
    case 5: {
        int customFPS;
        cout << "Введите FPS (1-60): ";
        cin >> customFPS;
        if (customFPS < 1) customFPS = 1;
        if (customFPS > 60) customFPS = 60;
        return customFPS;
    }
    default: return 10;
    }
}

void playAnimationOnce(const vector<string>& frames, int fps) {
    if (frames.empty()) return;

    hideCursor();
    clearConsole();

    int frameDelay = 1000 / fps;

    for (const auto& frame : frames) {
        setCursorPosition(0, 0);
        cout << frame;
        cout.flush();
        Sleep(frameDelay);
        clearConsole();
    }

    showCursor();
}

void playAnimationLoop(const vector<string>& frames, int fps) {
    if (frames.empty()) return;

    hideCursor();
    clearConsole();

    cout << "Анимация запущена в цикле. Нажмите любую клавишу для остановки..." << endl;
    Sleep(2000);
    clearConsole();

    int frameDelay = 1000 / fps;

    while (!_kbhit()) {
        for (const auto& frame : frames) {
            if (_kbhit()) break;

            setCursorPosition(0, 0);
            cout << frame;
            cout.flush();
            Sleep(frameDelay);
            clearConsole();
        }
    }

    _getch();
    showCursor();
}

void playAnimation(const vector<string>& frames) {
    if (frames.empty()) {
        cout << "Ошибка: анимация пуста или файл не найден!" << endl;
        system("pause");
        return;
    }

    int fps = selectFPS();

    clearConsole();
    cout << "Режим проигрывания:" << endl;
    cout << "1. Один раз" << endl;
    cout << "2. В цикле (остановка по любой клавише)" << endl;
    cout << "Выберите режим: ";

    int choice;
    cin >> choice;

    clearConsole();

    if (choice == 1) {
        playAnimationOnce(frames, fps);
    }
    else if (choice == 2) {
        playAnimationLoop(frames, fps);
    }
}

int main() {
    setlocale(LC_ALL, "Russian");

    vector<string> animationFiles = getAnimationFiles();

    if (animationFiles.empty()) {
        cout << "Файлы анимаций не найдены!" << endl;
        cout << "Убедитесь, что файлы начинаются с 'animation' и имеют расширение .txt" << endl;
        system("pause");
        return 1;
    }

    int choice;
    bool running = true;

    while (running) {
        displayMenu(animationFiles);
        cin >> choice;

        if (cin.fail()) {
            cin.clear();
            cin.ignore(10000, '\n');
            continue;
        }

        if (choice == animationFiles.size() + 1) {
            running = false;
        }
        else if (choice >= 1 && choice <= animationFiles.size()) {
            string selectedFile = animationFiles[choice - 1];
            vector<string> frames = readAnimationFrames(selectedFile);
            playAnimation(frames);
        }
        else {
            cout << "Неверный выбор!" << endl;
            system("pause");
        }
    }

    cout << "Выход из программы..." << endl;
    return 0;
}
