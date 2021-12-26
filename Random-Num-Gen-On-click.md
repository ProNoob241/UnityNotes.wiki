Generate Random numbers, with reference to calling other functions

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Spawn : MonoBehaviour
{
    // Update is called once per frame
    void Update()
    {
        if (Input.GetButtonDown("Fire1"))
            //Fire1 means mouse 1, can change what keys mean in Edit > Project Settings > Input Manager
        {
            int FinalResult = Counter();
            print("Final Restult =" + FinalResult);
            if (FinalResult >= 6)
            {
                print("Larger then 5");
            }
            else
            {
                print("Less Then 5");
            }
        }
    }


    int Counter()
    {
        int y = Random.Range(1, 10);
        int x = Random.Range(1, 10);
        int Number = Randomization(x, y);
        print(Number);
        return (Number);
    }

    public int Randomization(int x, int y)
    {
    int Testin = Random.Range(x, y);
    return (Testin);
    }
}
```