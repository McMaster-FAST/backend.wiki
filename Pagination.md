# Overview
Super easy to implement pagination in Django. Literally just `pagination_class = PaginationClass` on the viewset.
The default django paginator returns a full URL of where the next page can be found. This isn't really compatible with how our authFetch, and existing queries are setup so instead there is a custom paginator `OnlyPageNumberPagination`

You can specify how many rows/ items to return in a single page too. For questions I think a good number is 20. We can't display any more than that on a single page on the frontend, and even at 20 you still have to scroll which I doubt people will do, they will search instead.

Read the [docs](https://www.django-rest-framework.org/api-guide/pagination/#modifying-the-pagination-style) for more

# Some Non-Scientific Testing
Returning 230 questions at a time:

<img width="383" height="207" alt="Screenshot 2026-03-19 at 11 59 09 PM" src="https://github.com/user-attachments/assets/bfac06f7-03d3-4495-bd80-b94280f302d3" />

Return 100 questions at a time:

<img width="383" height="207" alt="Screenshot 2026-03-20 at 12 01 56 AM" src="https://github.com/user-attachments/assets/10aefc34-2632-4a74-b479-522133b489e7" />

Returning 20 questions at a time:

<img width="383" height="207" alt="Screenshot 2026-03-20 at 12 02 17 AM" src="https://github.com/user-attachments/assets/b812a1ca-b70c-4122-896b-38b61182e758" />
