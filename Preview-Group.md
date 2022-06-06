Some views might use several previews for different variations:

for example to preview view on different backgrounds:
```
import PreviewGroup

struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        PreviewGroup {
            ContentView()
                .background(Color.yellow)
            ContentView()
                .background(Color.green)
        }
    }
}
```

by using `PreviewGroup` instead of standard `SwiftUI.Group` we get snapshots for each element in the group:

    verifySnapshot(ContentView_Previews.self)

will produce 2 files from the above preview: 
  - `ContentView.1.png` with yellow background
  - `ContentView.2.png` with green background


Since PreviewGroup needs to be part of main app target, it can be install by linking with `SnapshotTestingPreviewGroup` library from Swift package.