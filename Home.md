#include <stdio.h> 
#include <stdlib.h>
#include <unistd.h> 
#include <pthread.h> 
#include <semaphore.h>

#define Total_cust 25

void *cust(void *num); 
void *barbr(void *); 
void rndWt(int secs);


sem_t wtngRoom; 
sem_t barbrChair; 
sem_t barbrPillow; 
sem_t stBelt;

int d = 0;

int main() 
{
 	pthread_t b; 
 	pthread_t t[Total_cust]; 
 	int j, o, nCstmrs, nChairs; int Nm[Total_cust]; 
 	printf("Max no. of Customers are 25. Enter no. of Customers and chairs.\n");
 	scanf("%d",&o);
 	nCstmrs = o; 
 	scanf("%d",&o);
 	nChairs = o;
 	if (nCstmrs > Total_cust) 
	{ 
 		printf("The max no. of Customers is %d.\n", Total_cust); 
 		return 0;
 	} 
 	printf("A solution to the sleeping barber problem using semaphores.\n"); 
 	for ( j= 1; j <= Total_cust; j++) 
	{ 
 		Nm[j] = j; 
 	} 
 	sem_init(&wtngRoom, 0, nChairs); 
 	sem_init(&barbrChair, 0, 1);
 	sem_init(&barbrPillow, 0, 0); 
 	sem_init(&stBelt, 0, 0); 
 
 	pthread_create(&b, NULL, barbr, NULL); 
 
 	// Create the Customers. 
 	for (j = 0; j < nCstmrs; j++) 
	{
 		pthread_create(&t[j], NULL, cust, (void *)&Nm[j]); 
 	}  
 	for (j = 0; j < nCstmrs; j++) 
	{ 
 		pthread_join(t[j],NULL); 
 	} 

 	d = 1; 
 	sem_post(&barbrPillow);
 	pthread_join(b,NULL); 
}

void *cust(void *n) 
{ 
	int num = *(int *)n; 
 	printf("cust %d leaving for barber shop.\n", num); 
 	rndWt(8); 
 	printf("cust %d arrived at barber shop.\n", num); 
 	sem_wait(&wtngRoom); 
 	printf("cust %d entering waiting room.\n", num);
 	sem_wait(&barbrChair); 
 	sem_post(&wtngRoom); 
 	printf("cust %d waking the barber.\n", num); 
 	sem_post(&barbrPillow);
 	sem_wait(&stBelt);
 	sem_post(&barbrChair); 
 	printf("cust %d leaving barber shop.\n", num); 
}

void *barbr(void *junk) 
{ 
	
 	while (!d) 
	{ 
 		printf("The barber is sleeping\n"); 
 		sem_wait(&barbrPillow);
 		if (!d) 
 		{ 
 			printf("The barber is cutting hair\n"); 
 			rndWt(3);
 			printf("The barber has finished cutting hair.\n"); 
 			sem_post(&stBelt); 
 		} 
 		else 
		{ 
 			printf("The barber is going home for the day.\n"); 
 		} 
 	}
}
 
void rndWt(int secs) 
{ 
	 int l = 1;
	 sleep(l); 
}
quest-2



#include<stdio.h>

int main()

{

int ct,i,m,t,remain,flag=0,time_quant;

int wt_time=0,turnaround_time=0,a[10],b[10],r[10];

printf("Enter Total Process:\t ");

scanf("%d",&m);

remain=m;

for(ct=0;ct<m;ct++)

{

printf("Enter Arrival Time and Burst Time for Process Process Number %d :",ct+1);

scanf("%d",&a[ct]);

scanf("%d",&b[ct]);

r[ct]=b[ct];

}

printf("Enter Time Quantum:\t");

scanf("%d",&time_quant);

printf("\n\nProcess\t|Turnaround Time|Waiting Time\n\n");

for(t=0,ct=0;remain!=0;)

{

if(r[ct]<=time_quant && r[ct]>0)

{

t+=r[ct];

r[ct]=0;

flag=1;

}

else if(r[ct]>0)

{

r[ct]-=time_quant;

t+=time_quant;

}

if(r[ct]==0 && flag==1)

{

remain--;

printf("P[%d]\t|\t%d\t|\t%d\n",ct+1,t-a[ct],t-a[ct]-b[ct]);

wt_time+=t-a[ct]-b[ct];

turnaround_time+=t-a[ct];

flag=0;

}

if(ct==m-1)

ct=0;

else if(a[ct+1]<=t)

ct++;

else

ct=0;

}

printf("\nAverage Waiting Time= %f\n",wt_time*1.0/m);

printf("Avg Turnaround Time = %f",turnaround_time*1.0/m);

return 0;

}

