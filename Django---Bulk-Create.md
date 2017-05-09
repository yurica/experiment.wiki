금주 [벤처창업웹프로그래밍2] 수업의 과제는 Django의 bulk_create() 메소드에 대한 포스팅을 하는 것이다.
나는 이 글에서 bulk_create 메소드에 대해 설명하고 Flask로 개발한 경험을 바탕으로 해당 메소드의 활용 가능성을 정리해보고자 한다.

bulk_create를 처음 본 순간, 메소드 이름으로부터 어떤 역할을 할지 유추할 수 있었다. 보통 벌크(bulk)라고 하면 대량으로 무언가 하는 느낌이고, bulk_create라고 하면 대량으로 어떤 오브젝트를 생성한다는 의미가 아닐까?

보통 이렇게 대량으로 어떤 오브젝트를 생성한다고 하면, 가장 대표적으로 테스트를 위해 더미 데이터를 생성해 저장하는 경우다. 기존 Flask에서는 해당 기능을 내가 직접 스크립트로 구현해서 작업했었다. Django에서는 이런 기능을 프레임워크 단에서 제공해주는지 호기심이 들었다. 먼저, bulk_create()가 어떤 메소드인지 정확히 알아보자.

&nbsp;
&nbsp;

# Bulk Create 란 무엇인가?

Django v1.9의 공식 명세는 bulk_create를 다음과 같이 설명한다.


## bulk_create() - Django Official Docs

**bulk_create(objs, batch_size=None)**

This method inserts the provided list of objects into the database in an efficient manner (generally only 1 query, no matter how many objects there are):


This has a number of caveats though:

* The model’s save() method will not be called, and the pre_save and post_save signals will not be sent.
* It does not work with child models in a multi-table inheritance scenario.
* If the model’s primary key is an AutoField it does not retrieve and set the primary key attribute, as save() does.
* It does not work with many-to-many relationships.


The **batch_size** parameter controls how many objects are created in single query. The default is to create all objects in one batch, except for SQLite where the default is such that at most 999 variables per query are used.


## Docs 분석

공식 명세의 핵심 설명 위주로 번역하자면, bulk_create()는 인자로 받은 오브젝트의 리스트를 데이터베이스에 효율적인 방법으로 저장하는 메소드이다. 여기서 효율적인 방법이란 얼마나 많은 오브젝트가 있던 간에 항상 하나의 쿼리로 작업을 수행한다는 것이다. 더불어, bulk_create를 사용할 때 주의할 사항과 batch_size 파라미터로 한 쿼리에 몇 개의 오브젝트를 생성할지 설정할 수 있다고 설명하고 있다.


확실히 이러한 구현 방식은 많은 오브젝트를 저장하는데 성능 향상을 가져올 수 있다고 생각한다. 일반적으로 더미 데이터는 수천, 수만개 이상 많은 수를 생성해서 저장해야 하는 경우가 많다. 하지만, 이 데이터별로 하나씩 For문을 돌면서 각각 쿼리를 보낸다면 데이터베이스 서버와 통신하는 부하, 각 insert 시마다 데이터베이스에서 수행하는 작업이 데이터의 개수에 비례해서 수행된다. 하지만, 쿼리를 한 번에 생성해 보낸다면 앞서 말한 작업들을 한번만 수행해도 되기 때문이다.


\s
\s
\s
\s
\s
\s

# 실습

## 에듀티켓 프로젝트 예시

에듀티켓 프로젝트를 진행하며, 예시 이미지를 생성하고 저장하는 코드를 아래와 같이 작성했었다.

Image Model Code
```python
class Image(db.Model):
    id = db.Column(db.Integer(), primary_key=True)
    name = db.Column(db.String(64), nullable=False)
    url = db.Column(db.String(512), nullable=False)

    def __str__(self):
        return self.name
```

Image Generator Code
```python
def generate_image(image_type):
    '''
    image_type은 어떤 이미지를 생성할 것인지 지정한다.
    0 : 대표 이미지
    1 : 썸네일 이미지
    '''
    image = Image()
    if image_type == 0:
        image.name = "죽여주는 이야기 대표 이미지 #1"
        image.url = "https://d13z8hplhnz8gr.cloudfront.net/images/2017-02-28_065529.898513___1_2.jpg"
    elif image_type == 1:
        image.name = "죽여주는 이야기 썸네일 이미지"
        image.url = "https://d13z8hplhnz8gr.cloudfront.net/images/2017-03-04_001307.176124____2.jpg"
    else:
        raise Exception("Image type is not valid")

    return image
```

CLI Commands Code
```python
@app.cli.command("fake_image")
@click.option('--count', default=1)
def fake_image(count):
    '''
    count에 지정된 갯수만큼 테스트용 콘텐츠를 만들어준다.
    '''
    for _ in range(count):
        image = generate_image()
        db.session.add(image)
    db.session.commit()
```

이를 bulk_create를 통해 DJango에서 구현해보자.

## DJango의 bulk_create를 이용한 구현