# byte[]

routinely there is mention of storing some array data as a byte[]
but no sample code

the benefit of byte[] is that you can store anything into it roughly. The second benifit is that the property does have a didChange event option

The previous way to do this was using BinaryFormatter but Microsoft warns against using it. It was simpler to use but you can see how that might be a security risk.

```csharp

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
#if UNITY_EDITOR
using UnityEditor;
#endif

using System.IO;
// using System.Runtime.Serialization.Formatters.Binary;


// notes and samples from these links

// https://www.bestprog.net/en/2021/02/18/c-classes-binaryreader-and-binarywriter-examples-of-solving-tasks/
// https://stackoverflow.com/a/21342690

// dont use the previous tool BinaryFormatter
// https://docs.microsoft.com/en-us/dotnet/standard/serialization/binaryformatter-security-guide

namespace BytesExample
{

public class BytesReadWriteExample : MonoBehaviour
{


    public string[] orignalSource = {
        "narf", "tacos", "muny", "aex092"
    };


    public byte[] superbytedata;
    public string[] unbytesuperdataArray;



   public byte[] SerializeZ(string[] dataP) {
      using (MemoryStream m = new MemoryStream()) {
         using (BinaryWriter writer = new BinaryWriter(m)) {
            writer.Write(dataP.Length);
            for (int i = 0; i < dataP.Length; i++)
            {
                writer.Write(dataP[i]);
            }
         }
         return m.ToArray();
      }
   }

    public string[] Desserialize(byte[] data) {
        using (MemoryStream _m = new MemoryStream(data)) {
            using (BinaryReader reader = new BinaryReader(_m)) {
                string[] _s = new string[reader.ReadInt32()];
                for (int i = 0; i < _s.Length; i++)
                {
                    _s[i] = reader.ReadString();
                }
                return _s;
            }
        }
    }


    public void byteArray(){
        superbytedata = SerializeZ(orignalSource);
    }


    public void unbyteArray(){
        unbytesuperdataArray = Desserialize(superbytedata);
    }

}



// android errors and does not compile if this is not wrapping the editor
#if UNITY_EDITOR

[CustomEditor(typeof(BytesReadWriteExample))]
public class BytesReadWriteExampleEditor : Editor
{
	public override void OnInspectorGUI()
	{
        DrawDefaultInspector();
        
		BytesReadWriteExample pick = (BytesReadWriteExample)target;
	
		if (GUILayout.Button("byteArray", GUILayout.Height(30))) {
            pick.byteArray();
        }
						
		if (GUILayout.Button("unbyteArray", GUILayout.Height(30))) {
            pick.unbyteArray();
        }
		
	}

}


#endif

}



``` 



You could make it a generic like the previous almost working BinaryFormatter system and T.
But ran into dont have a clue errors for dealing with array deserilizing.
But converting it to a Class worked great!! But dont wanna do that just yet

``` csharp


    public byte[] ToByteArray<T>(T obj)
    {
        if(obj == null)
            return null;
        BinaryFormatter bf = new BinaryFormatter();
        using(MemoryStream ms = new MemoryStream())
        {
            bf.Serialize(ms, obj);
            return ms.ToArray();
        }
    }


    public T FromByteArray<T>(byte[] data)
    {
        if(data == null)
            return default(T);
        BinaryFormatter bf = new BinaryFormatter();
        using(MemoryStream ms = new MemoryStream(data))
        {
            object obj = bf.Deserialize(ms);
            print(obj);
            return (T)obj;
        }
    }


```

