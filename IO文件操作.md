* fstream 
```
#include <fstream>
string input_path = "detection.txt";
string output_path = "out.txt"
ifstream detection_result(str);
ofstream out;
out.open(str);
if(!detection_result){
    cout << "unable to open detection result" << endl;
}
while(!deteciotn_result.eof()){
    int x;
    detection_result >> x;
    out << x ;
}
detection_result.close();
out.close();
```

