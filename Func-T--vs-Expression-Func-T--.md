Exemple pour merger du code entre un Func et un Expression of Func. C'est pas parfait mais ça répond à mon besoin:

``` c#

    public class PoCo
    {
        public int Id { get; set; }
        public string Titre { get; set; }
    }

    public sealed class QueryableCode : GenericCode<IQueryable<PoCo>, Expression<Func<PoCo, bool>>>
    {
        #region Overrides of GenericCode<IQueryable<PoCo>,Expression<Func<PoCo,bool>>>

        protected override Expression<Func<PoCo, bool>> DoCondition1( IQueryable<PoCo> source, int id ) => x => x.Id == id;

        protected override Expression<Func<PoCo, bool>> DoCondition2( IQueryable<PoCo> source, string titre )
        {
            titre = titre.Replace( '*', '%' );
            return x => System.Data.Entity.SqlServer.SqlFunctions.PatIndex( titre, x.Titre ) > 0;
        }

        protected override IQueryable<PoCo> Where( IQueryable<PoCo> sources, Expression<Func<PoCo, bool>> filtre ) => throw new NotImplementedException();

        #endregion
    }

    public sealed class EnumerableCode : GenericCode<IEnumerable<PoCo>, Func<PoCo, bool>>
    {
        #region Overrides of GenericCode<IEnumerable<Media>,Func<Media>>

        protected override Func<PoCo, bool> DoCondition1( IEnumerable<PoCo> source, int id ) => x => x.Id == id;
        protected override Func<PoCo, bool> DoCondition2( IEnumerable<PoCo> source, string titre ) => x => x.Titre.IndexOf( titre, StringComparison.OrdinalIgnoreCase ) != -1;

        protected override IEnumerable<PoCo> Where( IEnumerable<PoCo> sources, Func<PoCo, bool> filtre ) => sources.Where( filtre );

        #endregion
    }

    public abstract class GenericCode<T, TT>
    {
        public T Filter( T source, bool condition )
        {
            return Where( source, condition ? DoCondition1( source, 1 ) : DoCondition2( source, "Test" ) );
        }

        protected abstract TT DoCondition1( T source, int id );
        protected abstract TT DoCondition2( T source, string titre );

        protected abstract T Where( T sources, TT filtre );
    }
```