## 系統架構與 UML 類別圖 (Class Diagram)

本 UML Editor 專題採用了嚴謹的物件導向設計 (Object-Oriented Design)，並導入了以下核心設計模式：
* **State Pattern (狀態模式)**：處理 Canvas 與各種 Mode（選擇、畫圖、畫線）的解耦。
* **Composite Pattern (組合模式)**：處理單一圖形 (`BasicObject`) 與群組圖形 (`Composite`) 的統一操作與巢狀結構。

```mermaid
classDiagram
    %% 系統主程式與 UI 介面
    class UMLEditor {
        -Canvas canvas
        -ToolBar toolBar
        +main(String[] args)
    }

    class ToolBar {
        -List~Button~ buttons
        -Canvas canvas
        +onButtonClicked(String modeName)
    }
    UMLEditor *-- Canvas
    UMLEditor *-- ToolBar

    %% 核心畫布 (負責管理所有圖形與滑鼠事件分派)
    class Canvas {
        -List~Shape~ shapeList
        -Mode currentMode
        -int depthCounter
        +paintComponent(Graphics g)
        +setCurrentMode(Mode m)
        +addShape(Shape s)
        +removeShape(Shape s)
        +groupSelected()
        +ungroupSelected()
        +getShapeAt(int x, int y) Shape
        +resetSelection()
        +mousePressed(MouseEvent e)
        +mouseDragged(MouseEvent e)
        +mouseReleased(MouseEvent e)
    }

    %% 狀態模式 (State Pattern) - 工具列按鈕的行為
    class Mode {
        <<interface>>
        +mousePressed(MouseEvent e)
        +mouseDragged(MouseEvent e)
        +mouseReleased(MouseEvent e)
    }
    Canvas "1" --> "1" Mode : delegates events to

    class SelectMode {
        -Point startPoint
        -boolean isDragging
        -Shape targetShape
        +mousePressed(MouseEvent e)
        +mouseDragged(MouseEvent e)
        +mouseReleased(MouseEvent e)
        -checkInside(int x, int y) boolean
    }
    class CreateObjMode {
        -String objType
        +mousePressed(MouseEvent e)
        +mouseDragged(MouseEvent e)
        +mouseReleased(MouseEvent e)
    }
    class CreateLinkMode {
        -String linkType
        -Port startPort
        +mousePressed(MouseEvent e)
        +mouseDragged(MouseEvent e)
        +mouseReleased(MouseEvent e)
        -findPortAt(int x, int y) Port
    }
    Mode <|.. SelectMode
    Mode <|.. CreateObjMode
    Mode <|.. CreateLinkMode

    %% 圖形核心架構 (Composite Pattern)
    class Shape {
        <<abstract>>
        #int x
        #int y
        #int depth
        #boolean isSelected
        +draw(Graphics g)*
        +move(int dx, int dy)*
        +select()
        +unselect()
        +getDepth() int
        +setDepth(int d)
        +isInside(int x, int y) boolean*
    }
    Canvas "1" o-- "*" Shape : manages

    class Composite {
        -List~Shape~ children
        +Composite()
        +add(Shape s)
        +remove(Shape s)
        +draw(Graphics g)
        +move(int dx, int dy)
        +isInside(int x, int y) boolean
    }
    Shape <|-- Composite
    Composite "1" o-- "2..*" Shape : contains

    %% 基本物件 (Basic Objects)
    class BasicObject {
        <<abstract>>
        #int width
        #int height
        #String objectName
        #List~Port~ ports
        +BasicObject(int x, int y)
        +draw(Graphics g)*
        +move(int dx, int dy)
        +resize(int w, int h)
        +changeName(String name)
        +showPorts(Graphics g)
        +getPortAt(int x, int y) Port
        +isInside(int x, int y) boolean
        #updatePortPositions()
    }
    Shape <|-- BasicObject

    class Rect {
        +Rect(int x, int y)
        +draw(Graphics g)
    }
    class Oval {
        +Oval(int x, int y)
        +draw(Graphics g)
    }
    BasicObject <|-- Rect
    BasicObject <|-- Oval

    %% 連接點設計
    class Port {
        -int xOffset
        -int yOffset
        -int size
        -BasicObject parent
        +Port(BasicObject parent, int dx, int dy)
        +getCenterX() int
        +getCenterY() int
        +draw(Graphics g)
        +isInside(int px, int py) boolean
    }
    BasicObject "1" *-- "4..8" Port : owns

    %% 線條與連結設計
    class Link {
        <<abstract>>
        #Port sourcePort
        #Port targetPort
        +Link(Port src, Port target)
        +draw(Graphics g)*
        +move(int dx, int dy)
        +isInside(int x, int y) boolean
    }
    Shape <|-- Link
    Link --> "2" Port : connects

    class AssociationLink {
        +draw(Graphics g)
    }
    class GeneralizationLink {
        +draw(Graphics g)
    }
    class CompositionLink {
        +draw(Graphics g)
    }
    Link <|-- AssociationLink
    Link <|-- GeneralizationLink
    Link <|-- CompositionLink
```
