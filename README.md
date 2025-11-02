# level3-task14
#include <iostream>
using namespace std;

int main() {
    cout << "1-den 100-e qeder hem 3-e hem de 7-ye bolunen ededler: ";

    for (int i = 1; i <= 100; i++) {
        if (i % 3 == 0 && i % 7 == 0) {
            cout << i << " ";
        }
    }

    cout << endl;
    return 0;
}
