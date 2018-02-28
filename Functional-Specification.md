# Minimum Viable Product  

* [ ] InputView
    * [ ] Button
  * [ ] OutputView
    * [ ] BPM Graph
    * [ ] X-Axis Graph
    * [ ] Y-Axis Graph
  * [ ] DataModel
    * [ ] GetBPM

![](https://g.gravizo.com/svg?%20@startuml;%20%28*%29%20--%3E%20if%20%22Is%20there%20heart%20rate%20data?%22%20then;%20--%3E[false]%20%22Throw%20Error%22;%20else;%20--%3E[true]%20%22Get%20heart%20rate%20data%22%20as%20a0;%20endif;%20a0%20--%3E%20%22Display%22%20as%20D;%20D%20---%3E%20%22OutputView%22%20as%20outputView;%20D%20---%3E%20%22InputView%22%20as%20inputView;%20outputView%20-----%3E%20%22Graph%20of%20Heart%20Rate%20data%20combined%20with%20points%20that%20represent%20levels%20recorded%20as%20points%22;%20outputView%20-----%3E%20%22X%20Axis%20bar%20displaying%20time%22;%20outputView%20-----%3E%20%22Y%20Axis%20bar%20displaying%20BPM%22;%20inputView%20----%3E%20%22Display%20buttons%20to%20record%20current%20emotional%20;%20level%22;%20@enduml%20;)