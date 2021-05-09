```csharp

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
#if UNITY_EDITOR
using UnityEditor;
//using UnityEditorInternal;
#endif
using Normal.Realtime;
// using Normal.Realtime.Serialization;


namespace Narf
{
    

public class MakeClones : MonoBehaviour
{

    public GameObject clone;
    [SerializeField] private Realtime _realtime;

    public GameObject origin;

    void Start(){}

    void Update(){}

    public void Rebuild(){}


    public void BuildClone(){
        Vector3 pos = transform.position;
        if (origin != null) pos = origin.transform.position;
        
        GameObject gm = Realtime.Instantiate (
            clone.name,
            pos,
            Quaternion.identity,
            ownedByClient:true,
            preventOwnershipTakeover:false,
            destroyWhenOwnerOrLastClientLeaves:true,
            useInstance:_realtime);
    }

    public void RemoteTrigger(){
        BuildClone();
    }

}



// android errors and does not compile if this is not wrapping the editor
#if UNITY_EDITOR

[CustomEditor(typeof(MakeClones))]
public class MakeClonesEditor : Editor
{
	public override void OnInspectorGUI()
	{
        DrawDefaultInspector();
        
		MakeClones pick = (MakeClones)target;

		// if (GUILayout.Button("Rebuild")) {
        //    pick.Rebuild();
        // }
				
		if (GUILayout.Button("BuildClone", GUILayout.Height(40))) {
            pick.BuildClone();
        }
		
	}

}


#endif

}

```