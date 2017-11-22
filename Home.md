
Subject: que 
#include<stdio.h>
#include<stdlib.h>
#define MAX 50
int front=-1;
int rear=-1;
int queue[MAX];
void insert()
{
  int item;
  if(rear==MAX-1)
  {
          printf("overflow");
          }
        else
        {
                if(front==-1)
                front=0;
                printf("enter item to insert in queue");
                scanf("%d",&item);
                rear++;
                queue[rear]=item;
          }
}
void delet()
{
        if(front==-1||front>rear)
        {
                printf("queue is empty");

        }
        else
        {
                printf("element deleted from the queue is %d",queue[front]);
                front--;
        }
}
void display()
{
        int x;
        if(front==-1)
        {
                printf("queue is empty");
        }
        else
        {
                printf("queue is \n");
                for(x=front;x<=rear;x++)
                {
                        printf("%d\n",queue[x]);
                }
        }
}
int main()
{
        int i=1,j,k;
        int choice;
        while(i==1)
        {
        printf("enter choice for queue opereatio n\n");
        printf("1 for insertion \n");
        printf("2 for deletion\n");

        printf("3 for displaing nof the elements present in queue");
        printf("4 for exit");
        scanf("%d",&choice);

        switch(choice)
        {
                case 1:
                        insert();
                        break;
                case 2:
                        delet();
                        break;
                case 3:
                        display();
                        break;
                case 4:
                        exit(1);
                default:
                    printf("wrong choice");

        }
        printf("do want to continue type 1 else 0");
        scanf("%d",&i);

        }

}