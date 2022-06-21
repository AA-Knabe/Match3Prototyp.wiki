## Codierung
Die unterschiedlichen Blöcke können mit einem _enum_ definiert werden. Für jeden einzelen Block-Typ wird ein Prefab erstellt.

## Code-Samples
```c#
public class BlockInterface
{
    //Wert des Blocks
    public BlockTypes value; 

    //Platz im Grid
    public Point index;    
    
    /* Methode die beim Lösen eines Blockes etwas auslöst.
     * Bspw: Alle Blocke in einer Reihe zerstören
     */
    void OnSolved();
}
```

Point ist eine Klasse welche Berechnungen auf dem Grid vereinfacht und aus float 2D/3D Vectoren keinen Punkt auf dem Grid erzeugt.

```c#
public class Point
{
    public int x;
    public int y;

    public Point(int nx, int ny)
    {
        x = nx;
        y = ny;
    }

    public void Mult(int m);
    public void Add(Point p);
    public Vector2 ToVector();
    public bool Equals(Point p);

    public static Point fromVector(Vector2 v);
    public static Point fromVector(Vector3 v);
    public static int DistanceBetween(Point p, Point o);
    public static Point mult(Point p, int m);
    public static Point add(Point p, Point o);
    public static Point clone(Point p);

    public static Point zero;
    public static Point one;
    public static Point up;
    public static Point down;
    public static Point right;
    public static Point left;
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