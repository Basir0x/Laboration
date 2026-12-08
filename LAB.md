# Laboration: Med en AI-agent i jsoup

Namn:

## Del 1: Undersök

Svara kort och ange för varje svar var i koden du kontrollerade det (`ClassName.java:rad`).

1. Vad händer när man anropar `Jsoup.parse(String)`? Vilka klasser är inblandade?
   Metoden anropar `Parser.parse(html, "")`, som skapar en `HtmlTreeBuilder` och låter den läsa HTML-texten och bygga ett `Document` (Jsoup.java:77–79; Parser.java:280–282; TreeBuilder.java:81–85). De centrala klasserna är `Jsoup`, `Parser`, `HtmlTreeBuilder`, `TreeBuilder` och `Document`.
2. Vilka klasser ärver från `Node`? Vilka är abstrakta, och vad är `LeafNode` till för?
   Direkt ärver `Element` och `LeafNode` från `Node`; via dem ärver även `Document` och `FormElement`, samt `Comment`, `DataNode`, `DocumentType`, `ProcessingInstruction`, `TextNode` och `XmlDeclaration`. `Node` och `LeafNode` är abstrakta. `LeafNode` är gemensam basklass för noder utan barn, till exempel text- och kommentarsnoder (Node.java:26; Element.java:50; LeafNode.java:10–13; Document.java:26; FormElement.java:22; Comment.java:13; DataNode.java:9; DocumentType.java:13; ProcessingInstruction.java:16; TextNode.java:12; XmlDeclaration.java:12).
3. Vad är `NodeVisitor`? Ge ett exempel på en klass i jsoup som implementerar det.
   `NodeVisitor` är ett gränssnitt för djup-först-traversering av noder, med `head` när en nod nås och `tail` efter dess barn; `tail` är valfri (NodeVisitor.java:7–13, 26–27, 50, 63). Exempel: `HtmlToPlainText.FormattingVisitor` (HtmlToPlainText.java:69–77).

**Klassdiagram:** Kunde agenten slutföra uppgiften? I vilket format skapade agenten diagrammet? Stämmer diagrammet överens med koden?

Ja. En jämförelse med koden visar att diagrammets 21 top-level-klasser och de markerade arv- och gränssnittsrelationerna stämmer (Node.java:26; LeafNode.java:12; Element.java:50; Attribute.java:20; Attributes.java:46; NodeIterator.java:17; Printer.java:14). Diagrammet är skrivet i Mermaid och är en översikt: fält, metoder, associationer och nästlade typer visas inte.

```mermaid
classDiagram
    class Node {
        <<abstract>>
    }
    class LeafNode {
        <<abstract>>
    }
    class Element
    class Document
    class FormElement
    class Comment
    class DataNode
    class DocumentType
    class ProcessingInstruction
    class TextNode
    class CDataNode
    class XmlDeclaration

    class Attribute
    class Attributes
    class Entities
    class EntitiesData
    class NodeInternals
    class NodeIterator
    class NodeUtils
    class Printer
    class Range

    class Cloneable {
        <<interface>>
    }
    class Iterable {
        <<interface>>
    }
    class Iterator {
        <<interface>>
    }
    class MapEntry {
        <<interface>>
    }
    class NodeFilter {
        <<interface>>
    }

    Node <|-- LeafNode
    Node <|-- Element
    Element <|-- Document
    Element <|-- FormElement
    LeafNode <|-- Comment
    LeafNode <|-- DataNode
    LeafNode <|-- DocumentType
    LeafNode <|-- ProcessingInstruction
    LeafNode <|-- TextNode
    TextNode <|-- CDataNode
    LeafNode <|-- XmlDeclaration

    Node ..|> Cloneable
    Attribute ..|> Cloneable
    Attributes ..|> Cloneable
    Element ..|> Iterable : Iterable Element
    Attributes ..|> Iterable : Iterable Attribute
    Attribute ..|> MapEntry : java.util.Map.Entry
    NodeIterator ..|> Iterator
    Printer ..|> NodeFilter
```

`Cloneable`, `Iterable`, `Iterator` och `Map.Entry` är Java-gränssnitt; `NodeFilter` finns i `org.jsoup.select`. Arv och gränssnitt i diagrammet överensstämmer med klassdeklarationerna i `org.jsoup.nodes`.

Diagrammet finns även som SVG-bild i [uml/jsoup-nodes-class-diagram.svg](uml/jsoup-nodes-class-diagram.svg):

![Klassdiagram över org.jsoup.nodes](uml/jsoup-nodes-class-diagram.svg)

## Del 2 och 3: Bygg och granska

Besvara följande för varje uppgift (1-4) du/ni hunnit med:

1. **Allmänt resultat**: Kunde agenten slutföra uppgiften? Behövdes det upprepade promptningar?
2. **Korrekthet**: Är testfallen skrivna av agenten korrekta och tillräckliga?
3. **Stil**: Följer koden samma stil som det övriga projektet (Javadoc, namngivning, etc)?
4. **Inkapsling och SOLID**: Är det rätt klass som har fått ansvaret? Har agenten gjort något publikt som borde vara privat?
5. **Övrig förbättringspotential**: Finns det t.ex. upprepad kod, eller kod som är krångligare än den behöver vara?

## Reflektion

1. Var var AI:n till mest nytta, och var gjorde den mest fel?
2. Hur visste du att koden var rätt? Vad betydde testerna för det?
3. Vad skulle du behöva kunna för att arbeta så här på ett jobb, som du inte kunde före kursen?
