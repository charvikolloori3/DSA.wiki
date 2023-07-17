#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>
#include <string.h>

#define MAX_SIZE 100

typedef struct {
    char name[50];
    int age;
    char gender;
} Ticket;

typedef struct {
    Ticket queue[MAX_SIZE];
    int front;
    int rear;
} Queue;

void initialize(Queue *q) {
    q->front = -1;
    q->rear = -1;
}

bool is_empty(Queue *q) {
    return q->front == -1;
}

bool is_full(Queue *q) {
    return (q->rear + 1) % MAX_SIZE == q->front;
}

void enqueue(Queue *q, Ticket ticket) {
    if (is_full(q)) {
        printf("Queue overflow\n");
        return;
    }

    if (is_empty(q)) {
        q->front = 0;
        q->rear = 0;
    } else {
        q->rear = (q->rear + 1) % MAX_SIZE;
    }

    q->queue[q->rear] = ticket;
}

Ticket dequeue(Queue *q) {
    if (is_empty(q)) {
        printf("Queue underflow\n");
        Ticket emptyTicket;
        strcpy(emptyTicket.name, "");
        emptyTicket.age = 0;
        emptyTicket.gender = ' ';
        return emptyTicket;
    }

    Ticket ticket = q->queue[q->front];

    if (q->front == q->rear) {
        q->front = -1;
        q->rear = -1;
    } else {
        q->front = (q->front + 1) % MAX_SIZE;
    }

    return ticket;
}

void sort_tickets(Queue *q) {
    int n = q->rear - q->front + 1;
    Ticket temp;

    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (q->queue[q->front + j].age < q->queue[q->front + j + 1].age) {
                temp = q->queue[q->front + j];
                q->queue[q->front + j] = q->queue[q->front + j + 1];
                q->queue[q->front + j + 1] = temp;
            }
        }
    }
}

int main() {
    Queue ticket_queue;
    initialize(&ticket_queue);

    int num_tickets;
    printf("Enter the number of tickets to be issued: ");
    scanf("%d", &num_tickets);

    for (int i = 0; i < num_tickets; i++) {
        Ticket ticket;
        printf("\nTicket %d:\n", i + 1);
        printf("Enter the name of the senior citizen: ");
        scanf("%s", ticket.name);
        printf("Enter the age of the senior citizen: ");
        scanf("%d", &ticket.age);
        printf("Enter the gender (M/F) of the senior citizen: ");
        scanf(" %c", &ticket.gender);

        enqueue(&ticket_queue, ticket);
        printf("Ticket issued successfully.\n");
    }

    sort_tickets(&ticket_queue);

    printf("\nSenior Citizens with Tickets (Sorted by Age in Descending Order):\n");
    while (!is_empty(&ticket_queue)) {
        Ticket ticket = dequeue(&ticket_queue);
        printf("Name: %s, Age: %d, Gender: %c\n", ticket.name, ticket.age, ticket.gender);
    }

    return (0);
}

