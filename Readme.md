1- Book.objects.filter(price__lt=40).values_list('title', flat=True)


2- Book.objects.filter(title__icontains='django', rating__gt=4.0)

3 - Author.objects.filter(age__gte=25, age__lte=40)


4 - Book.objects.filter(Q(pub_date__lt="2020-01-01") | Q(price__gt=50))

5 - Book.objects.exclude(rating=5)

6 - Book.objects.filter(Q(title__startswith="A") | Q(title__endswith="Z"))

7 - Author.objects.filter(Q(name__icontains="john") | Q(age__gt=60))

8 - Book.objects.filter(Q(price__lt=10) | Q(price__gt=30))

9 - Book.objects.filter(Q(stock=0) | Q(rating__isnull=True))

10 - Author.objects.filter(name__startswith="M", age__lt=30)

11 - Book.objects.filter(Q(title__startswith="A") | Q(author__name__icontains="John"))

12 - Book.objects.filter(Q(title__icontains=keyword) | Q(author__name__icontains=keyword))

13 - Book.objects.filter(Q(price__lt=10, rating__lt=3) | Q(price__gt=80))

14 - Author.objects.filter(Q(books__price__gt=50) | Q(books__rating__lt=2)).distinct()

15 - Book.objects.filter(Q(pub_date__year=2020) | Q(rating__gte=4, stock__lt=5))

16 - Book.objects.filter(Q(author__age__gt=50) | Q(author__age__lt=20))

17 - Book.objects.filter(title__icontains="python").exclude(rating__isnull=True)

18 - Book.objects.filter(title__icontains="AI").filter(Q(price__lt=30) | Q(stock__gt=20))

19 - Author.objects.annotate(book_count=Count('books'), stock_sum=Sum('books__stock')).filter(Q(book_count=0) | Q(stock_sum=0))

20 - Book.objects.filter(Q(price__gte=20, price__lte=40) | Q(rating__gte=4, rating__lte=5))

21 - Book.objects.filter(stock__lt=F('price'))

22 - Book.objects.update(price=F('price') + 10)

23 - Book.objects.filter(rating__gt=4).update(stock=F('stock') - 2)

24 - Book.objects.filter(price__gte=F('rating') * 2)

25 - Book.objects.update(price=F('price') * 0.9)

26 - Book.objects.filter(author__age__gt=F('price'))

27 - Book.objects.filter(price__lt=20).update(stock=F('stock') + 5)

28 - Book.objects.filter(rating=F('price'))

29 - Book.objects.annotate(value=F('price') * F('stock')).filter(value__gt=500)

30 - for book in Book.objects.all():
         tmp = book.price
         book.price = book.rating
         book.rating = tmp
         book.save()