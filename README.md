# task-4-array

#include <iostream>
using namespace std;

int main() {

   int arr{5} (1,2,3,4,5) 
   int* ptr = arr; 

cout << "original array:" << endl; 

    for (int x = 0; x < 5 x++) {
        cout << *(ptr + x ) << ""; 

    }
cout << endl;

    for (int x = 0; x < 5 x++) {
        *(ptr + 1 ) +=2;

cout << "Modified array:" << endl;
for (int x = 0; x < 5; x++) {
        cout << arr[x] << "";

}

cout << endl;

return 0;

    }
