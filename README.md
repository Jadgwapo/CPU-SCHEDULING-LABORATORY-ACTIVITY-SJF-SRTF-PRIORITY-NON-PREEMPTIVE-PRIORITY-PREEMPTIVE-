#include <iostream>
#include <vector>
#include <climits>
#include <string>

using namespace std;

struct Process {
    string pid;
    int arrival;
    int burst;
    int priority;
    int remaining;
    int completion;
    int waiting;
    int turnaround;
};

// Build dataset without brace-init (safe for old compilers)
vector<Process> initData() {
    vector<Process> p;

    Process t;

    t.pid = "A"; t.arrival = 0; t.burst = 7; t.priority = 3;
    t.remaining = t.burst; t.completion = 0; t.waiting = 0; t.turnaround = 0;
    p.push_back(t);

    t.pid = "B"; t.arrival = 2; t.burst = 4; t.priority = 1;
    t.remaining = t.burst; t.completion = 0; t.waiting = 0; t.turnaround = 0;
    p.push_back(t);

    t.pid = "C"; t.arrival = 4; t.burst = 1; t.priority = 4;
    t.remaining = t.burst; t.completion = 0; t.waiting = 0; t.turnaround = 0;
    p.push_back(t);

    t.pid = "D"; t.arrival = 5; t.burst = 6; t.priority = 2;
    t.remaining = t.burst; t.completion = 0; t.waiting = 0; t.turnaround = 0;
    p.push_back(t);

    t.pid = "E"; t.arrival = 6; t.burst = 3; t.priority = 5;
    t.remaining = t.burst; t.completion = 0; t.waiting = 0; t.turnaround = 0;
    p.push_back(t);

    return p;
}

void printTable(const vector<Process>& p) {
    double avgWT = 0, avgTAT = 0;
    cout << "\nPID\tAT\tBT\tP\tCT\tWT\tTAT\n";
    for (size_t i = 0; i < p.size(); ++i) {
        cout << p[i].pid << "\t"
             << p[i].arrival << "\t"
             << p[i].burst << "\t"
             << p[i].priority << "\t"
             << p[i].completion << "\t"
             << p[i].waiting << "\t"
             << p[i].turnaround << "\n";

        avgWT += p[i].waiting;
        avgTAT += p[i].turnaround;
    }
    cout << "\nAverage Waiting Time: " << (avgWT / p.size())
         << "\nAverage Turnaround Time: " << (avgTAT / p.size()) << "\n";
}

void SJF() {
    cout << "\n===== SJF (Non-Preemptive) =====\n";
    vector<Process> p = initData();
    vector<bool> done(p.size(), false);
    int time = 0, completed = 0;

    while (completed < (int)p.size()) {
        int idx = -1;
        int mini = INT_MAX;

        for (int i = 0; i < (int)p.size(); ++i) {
            if (!done[i] && p[i].arrival <= time && p[i].burst < mini) {
                mini = p[i].burst;
                idx = i;
            }
        }

        if (idx == -1) { time++; continue; }

        time += p[idx].burst;
        p[idx].completion = time;
        p[idx].turnaround = p[idx].completion - p[idx].arrival;
        p[idx].waiting = p[idx].turnaround - p[idx].burst;

        done[idx] = true;
        completed++;
    }

    printTable(p);
}

void SRTF() {
    cout << "\n===== SRTF (Preemptive SJF) =====\n";
    vector<Process> p = initData();
    int time = 0, completed = 0;

    while (completed < (int)p.size()) {
        int idx = -1;
        int mini = INT_MAX;

        for (int i = 0; i < (int)p.size(); ++i) {
            if (p[i].arrival <= time && p[i].remaining > 0 && p[i].remaining < mini) {
                mini = p[i].remaining;
                idx = i;
            }
        }

        if (idx == -1) { time++; continue; }

        p[idx].remaining--;
        time++;

        if (p[idx].remaining == 0) {
            p[idx].completion = time;
            p[idx].turnaround = p[idx].completion - p[idx].arrival;
            p[idx].waiting = p[idx].turnaround - p[idx].burst;
            completed++;
        }
    }

    printTable(p);
}

void priorityNon() {
    cout << "\n===== Priority (Non-Preemptive) =====\n";
    vector<Process> p = initData();
    vector<bool> done(p.size(), false);
    int time = 0, completed = 0;

    while (completed < (int)p.size()) {
        int idx = -1;
        int best = INT_MAX;

        for (int i = 0; i < (int)p.size(); ++i) {
            if (!done[i] && p[i].arrival <= time && p[i].priority < best) {
                best = p[i].priority;
                idx = i;
            }
        }

        if (idx == -1) { time++; continue; }

        time += p[idx].burst;
        p[idx].completion = time;
        p[idx].turnaround = p[idx].completion - p[idx].arrival;
        p[idx].waiting = p[idx].turnaround - p[idx].burst;

        done[idx] = true;
        completed++;
    }

    printTable(p);
}

void priorityPre() {
    cout << "\n===== Priority (Preemptive) =====\n";
    vector<Process> p = initData();
    int time = 0, completed = 0;

    while (completed < (int)p.size()) {
        int idx = -1;
        int best = INT_MAX;

        for (int i = 0; i < (int)p.size(); ++i) {
            if (p[i].arrival <= time && p[i].remaining > 0 && p[i].priority < best) {
                best = p[i].priority;
                idx = i;
            }
        }

        if (idx == -1) { time++; continue; }

        p[idx].remaining--;
        time++;

        if (p[idx].remaining == 0) {
            p[idx].completion = time;
            p[idx].turnaround = p[idx].completion - p[idx].arrival;
            p[idx].waiting = p[idx].turnaround - p[idx].burst;
            completed++;
        }
    }

    printTable(p);
}

int main() {
    SJF();
    SRTF();
    priorityNon();
    priorityPre();
    return 0;
}

