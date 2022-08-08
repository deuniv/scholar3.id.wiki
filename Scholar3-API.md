# API Links

https://api.scholar3.id/

# Introduction

```
WARNING: This is a alpha API
This API is alpha and not production complete yet, which means that we could change schemas and endpoints at any time without warning or notice to you. When this API is production ready, we will remove this alpha warning and will endeavor to ensure that there are no changes going forward unless a major change to the protocol itself is required.
```

Welcome to the API docs for Scholar3 Protocol. We aim to highlight all the endpoints which are exposed on the public API and explain how to use them and what they return.

The API gives us a lot of benefits but the main one is a schema first approach. We believe for mass adoption and building of Scholar3 we need the tools to be super easy and abstract away as much as the blockchain stuff as we can. You will see how we did this with our schema, everything should just make sense without having a deep technical understanding of how the protocol works or having to understand Solidity.

As the protocol data on the blockchain is very relational, our indexer does all the work for you. Mapping it into our cloud database decoded and in a relational manner optimized for fast fetching. This allows you to query us with the same speed as if you were querying Twitter for example.

We have packed the API with a lot of features and will be continuing to develop and improve it. By using this API in your application you automatically inherit many of these improvements.

We hope you like it and any feedback you have is extremely welcomed.

# Get Profile By Scholar Id

URL: https://api.scholar3.id/scholar/{scholar_id}

Example Response:
```
{
    "attributes": [
        {
            "trait_type": "Name",
            "value": "Bo Li"
        },
        {
            "trait_type": "ScholarId",
            "value": "1"
        }
    ],
    "description": "Bo Li",
    "external_url": "https://7l0593rc6k.execute-api.us-east-1.amazonaws.com/details?url=1",
    "image": "https://deknow-public.s3.amazonaws.com/D_Scholar_icon2.jpeg",
    "name": "DeKnow Scholar - Bo Li",
    "papers": [
        {
            "authors": "K Eykholt, I Evtimov, E Fernandes, B Li, A Rahmati, C Xiao, A Prakash, ...",
            "link": "https://scholar.google.com//citations?view_op=view_citation&hl=en&oe=ASCII&user=K8vJkTcAAAAJ&citation_for_view=K8vJkTcAAAAJ:KEHW5XCvxlQC",
            "publication_date": "2018",
            "publication_id": "11191316420978156845",
            "source": "Proceedings of the IEEE Conference on Computer Vision and Pattern …, 2018",
            "title": "Robust physical-world attacks on deep learning visual classification"
        },
        {
            "authors": "X Chen, C Liu, B Li, K Lu, D Song",
            "link": "https://scholar.google.com//citations?view_op=view_citation&hl=en&oe=ASCII&user=K8vJkTcAAAAJ&citation_for_view=K8vJkTcAAAAJ:MagRZZew-58C",
            "publication_date": "2017",
            "publication_id": "10754564719271014682",
            "source": "arXiv preprint arXiv:1712.05526, 2017",
            "title": "Targeted backdoor attacks on deep learning systems using data poisoning"
        },
        {
            "authors": "C Xiao, B Li, JY Zhu, W He, M Liu, D Song",
            "link": "https://scholar.google.com//citations?view_op=view_citation&hl=en&oe=ASCII&user=K8vJkTcAAAAJ&citation_for_view=K8vJkTcAAAAJ:n35PH7pn8T4C",
            "publication_date": "2018",
            "publication_id": "12845583525649303247",
            "source": "arXiv preprint arXiv:1801.02610, 2018",
            "title": "Generating adversarial examples with adversarial networks"
        },
        {
            "authors": "I Evtimov, K Eykholt, E Fernandes, T Kohno, B Li, A Prakash, A Rahmati, ...",
            "link": "https://scholar.google.com//citations?view_op=view_citation&hl=en&oe=ASCII&user=K8vJkTcAAAAJ&citation_for_view=K8vJkTcAAAAJ:VcGLcUShYXsC",
            "publication_date": "2017",
            "publication_id": "1012625801062934896",
            "source": "arXiv preprint arXiv:1707.08945 2 (3), 4, 2017",
            "title": "Robust physical-world attacks on machine learning models"
        },
        {
            "authors": "M Jagielski, A Oprea, B Biggio, C Liu, C Nita-Rotaru, B Li",
            "link": "https://scholar.google.com//citations?view_op=view_citation&hl=en&oe=ASCII&user=K8vJkTcAAAAJ&citation_for_view=K8vJkTcAAAAJ:lLDkS9sB7dAC",
            "publication_date": "2018",
            "publication_id": "8427189551292568466",
            "source": "2018 IEEE Symposium on Security and Privacy (SP), 19-35, 2018",
            "title": "Manipulating machine learning: Poisoning attacks and countermeasures for regression learning"
        }
    ]
}
```