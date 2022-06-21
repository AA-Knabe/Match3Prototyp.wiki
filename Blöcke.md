## Codierung
Die unterschiedlichen Blöcke können mit einem _enum_ definiert werden. Für jeden einzelen Block-Typ wird ein Prefab erstellt.

## Code-Samples
```c#
interface BlockInterface
{
    //Wert des Blocks
    BlockTypes value; 

    //Platz im Grid
    Point index;    
    
    /* Methode die beim Lösen eines Blockes etwas auslöst.
     * Bspw: Alle Blocke in einer Reihe zerstören
     */
    void OnSolved();
}
```

```c#
public enum BlockTypes {
    Blau,
    Rot,
    Gruen,
    Orange,
    Lila,
    Sonderblock1,
    Sonderblock2,
    ...
}
```