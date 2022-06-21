Eine Stage/Level kann durch ein Scriptable Object dargestellt werden.

## Code-Sample
```c#
public class StageSO : ScriptableObject
{
    //Definiert das Layout des Grids
    public ArrayLayout boardLayout;

    //Mögliche Blöcke die in dem Level/Stage vorkommen können
    public GameObject[] possibleBlocks;

    /* Lösung bspw. vorgebenes Muster. Könnte auch ein Enum Array sein, da
     * nur die Reihenfolge der Blockwerte eine Rolle spielt.
     */
    public BlockTypes[] templateBlocks;
}
```