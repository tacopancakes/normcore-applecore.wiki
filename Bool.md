## Bool
This handles two uses of bool. One it sets a bool over the network and with that We can also SetActive(val). In the authors case can be used for a video player

There's also a basic editorUI button that uses the bool value gggg to send its results to SetHasSwappedActiveState(val)




```csharp
  namespace Narf
  {

  [RealtimeModel]
  public partial class TestSetActiveSyncModel
  {   
      // have to use _ and lowercase cause normcore says so....
      [RealtimeProperty(1,true, true)]
      private bool _hasSwappedActiveState;
      // private RealtimeArray<RibbonPointModel> _ribbonPoints;

  }


```


## Controller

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

  // the code parser is not showing the brackets without spaces
  public class TestSetActiveSync : RealtimeComponent< TestSetActiveSyncModel >
  {
      void Start(){}

      void Update(){}

      public void Rebuild(){}

      public GameObject testThing;

      public bool hasSwappedActiveState;

      public bool ggggg = false;

      // this is from the models third true argument
      protected override void OnRealtimeModelReplaced(TestSetActiveSyncModel previousModel, TestSetActiveSyncModel currentModel) {
          if (previousModel != null) {
              previousModel.hasSwappedActiveStateDidChange -= HasSwappedActiveStateDidChange;
          }

          if (currentModel != null) {
              if (currentModel.isFreshModel)
                  currentModel.hasSwappedActiveState = hasSwappedActiveState;

              UpdateHasSwappedActiveState();
              currentModel.hasSwappedActiveStateDidChange += HasSwappedActiveStateDidChange;
          }
      }

      // seems redundent but its used in the above event senders
      private void HasSwappedActiveStateDidChange(TestSetActiveSyncModel model, bool value) {
          UpdateHasSwappedActiveState();
      }

      // Cram everything logics here
      private void UpdateHasSwappedActiveState() {
          hasSwappedActiveState = model.hasSwappedActiveState;
          testThing.SetActive(model.hasSwappedActiveState);
          if (testThing.activeSelf)
          {
              testThing.GetComponent<RealtimeView>().RequestOwnership();
              testThing.GetComponent<RealtimeTransform>().RequestOwnership();
          }
      }

      // use for remote access like SendMessage or direct Component method call
      public void SetHasSwappedActiveState(bool val) {
          model.hasSwappedActiveState = val;
      }

  }



  // android errors and does not compile if this is not wrapping the editor
  #if UNITY_EDITOR

  [CustomEditor(typeof(TestSetActiveSync))]
  public class TestSetActiveSyncEditor : Editor
  {
    public override void OnInspectorGUI()
    {
          DrawDefaultInspector();

      TestSetActiveSync pick = (TestSetActiveSync)target;

      if (GUILayout.Button("SetHasSwappedActiveState", GUILayout.Height(40))) {
              pick.SetHasSwappedActiveState(pick.ggggg);
          }

    }

  }


  #endif

  }

```


## Controller without stuff

```csharp


  using Normal.Realtime;



  public class TestSetActiveSync : RealtimeComponent< TestSetActiveSyncModel >
  {


      public GameObject testThing;

      public bool hasSwappedActiveState;


      protected override void OnRealtimeModelReplaced(TestSetActiveSyncModel previousModel, TestSetActiveSyncModel currentModel) {
          if (previousModel != null) {
              previousModel.hasSwappedActiveStateDidChange -= HasSwappedActiveStateDidChange;
          }

          if (currentModel != null) {
              if (currentModel.isFreshModel)
                  currentModel.hasSwappedActiveState = hasSwappedActiveState;

              UpdateHasSwappedActiveState();
              currentModel.hasSwappedActiveStateDidChange += HasSwappedActiveStateDidChange;
          }
      }

      private void HasSwappedActiveStateDidChange(TestSetActiveSyncModel model, bool value) {
          UpdateHasSwappedActiveState();
      }

      // Cram everything logics here
      private void UpdateHasSwappedActiveState() {
          hasSwappedActiveState = model.hasSwappedActiveState;
          testThing.SetActive(model.hasSwappedActiveState);
          if (testThing.activeSelf)
          {
              testThing.GetComponent<RealtimeView>().RequestOwnership();
              testThing.GetComponent<RealtimeTransform>().RequestOwnership();
          }
      }

      public void SetHasSwappedActiveState(bool val) {
          model.hasSwappedActiveState = val;
      }


```