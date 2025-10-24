Category.objects.all()

<QuerySet [<Category: FIne category 2>, <Category: FIne category 3>, <Category: Fine_category>]>

Category.objects.get(id=3)

<Category: FIne category 3>

Category.objects.filter(name__istartswith='F')

<QuerySet [<Category: FIne category 2>, <Category: FIne category 3>, <Category: Fine_category>]>

Topic.objects.values_list('category__name', flat=True).distinct()

<QuerySet ['Fine_category']>

Post.objects.order_by('-title').values_list('title', flat=True)

<QuerySet ['POst_mega_super_fine']>

Category.objects.create(name='FIne_category_for_BOSS', description='Fine sh1t')

<Category: FIne_category_for_BOSS>