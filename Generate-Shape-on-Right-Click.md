Must be linked to an object to both host the script, as well as an object to generate from.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class NewBehaviourScript : MonoBehaviour
{
    int x = 0;
    //create variable at the start, outside of Update to not have it reset every frame. 

    public GameObject block;
    //Creates slot to store object for the 'block' variable within this script

    // Update is called once per frame
    void Update()
    {
        if (Input.GetButtonDown("Fire2"))
            //Triggers on pressing Mouse2 Down
        {
            Gen();
        }
    }

    void Gen()
    {
        x += 40;
        //adds 40 to the Y Axis each call
        Instantiate(block, new Vector3(100, x, 0), Quaternion.identity);
        //Instantiate gens a new object based on the 'block' stored object,
        //generates it at the following co-ordinates of new Vector3(x, y, z)
        //Last part seems to help Unity ID the object.
    }
}

```