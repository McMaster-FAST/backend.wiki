Super easy to implement pagination in Django. Literally just `pagination_class = PaginationClass` on the viewset.
The default django paginator returns a full URL of where the next page can be found. This isn't really compatible with how our authFetch, and existing queries are setup so instead there is a custom paginator `OnlyPageNumberPagination`

You can specify how many rows/ items to return in a single page too. For questions I think a good number is 20. We can't display any more than that on a single page on the frontend, and even at 20 you still have to scroll which I doubt people will do, they will search instead.

Read the [docs](https://www.django-rest-framework.org/api-guide/pagination/#modifying-the-pagination-style) for more