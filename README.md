#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_VOTERS 100
#define MAX_CANDIDATES 5

// Structure for Voter
typedef struct {
    char voterID[20];
    int hasVoted;
} Voter;

// Structure for Candidate
typedef struct {
    char name[30];
    int voteCount;
} Candidate;

// Simple checksum function
int checksum(const char *str) {
    int sum = 0;
    for (int i = 0; str[i] != '\0'; i++) {
        sum += str[i];
    }
    return sum % 256; // simple integrity check
}

int main() {
    Voter voters[MAX_VOTERS];
    Candidate candidates[MAX_CANDIDATES] = {
        {"Indhu", 0},
        {"Aafrin", 0},
        {"Gayathri", 0},
        {"Shivani", 0},
        {"Priya", 0}
    };

    int voterCount = 0;
    FILE *logFile = fopen("audit_log.txt", "a");
    if (!logFile) {
        printf("Error opening log file.\n");
        return 1;
    }

    int choice;
    char voterID[20];

    while (1) {
        printf("\n--- Voting System ---\n");
        printf("Enter Voter ID (or type 'exit' to quit): ");
        scanf("%s", voterID);

        if (strcmp(voterID, "exit") == 0) break;

        // Check if voter already exists
        int found = -1;
        for (int i = 0; i < voterCount; i++) {
            if (strcmp(voters[i].voterID, voterID) == 0) {
                found = i;
                break;
            }
        }

        if (found != -1 && voters[found].hasVoted) {
            printf("Duplicate vote detected! You have already voted.\n");
            continue;
        }

        if (found == -1) {
            strcpy(voters[voterCount].voterID, voterID);
            voters[voterCount].hasVoted = 0;
            found = voterCount;
            voterCount++;
        }

        printf("Candidates:\n");
        for (int i = 0; i < MAX_CANDIDATES; i++) {
            printf("%d. %s\n", i + 1, candidates[i].name);
        }

        printf("Enter your choice (1-%d): ", MAX_CANDIDATES);
        scanf("%d", &choice);

        if (choice < 1 || choice > MAX_CANDIDATES) {
            printf("Invalid choice.\n");
            continue;
        }

        candidates[choice - 1].voteCount++;
        voters[found].hasVoted = 1;

        // Log vote with checksum
        int cs = checksum(voterID);
        fprintf(logFile, "VoterID:%s Candidate:%s Checksum:%d\n",
                voterID, candidates[choice - 1].name, cs);

        printf("Vote cast successfully!\n");
    }

    fclose(logFile);

    printf("\n--- Voting Results ---\n");
    for (int i = 0; i < MAX_CANDIDATES; i++) {
        printf("%s: %d votes\n", candidates[i].name, candidates[i].voteCount);
    }

    return 0;
}
