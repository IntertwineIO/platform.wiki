This guide details how the python console can be used with Intertwine.

# Setup

From the python console (python or ipython):

    from alchy import Manager
    from alchy.model import extend_declarative_base

    from config import DevConfig
    from data.data_process import decode
    from intertwine import IntertwineModel
    from intertwine.trackable import Trackable

    db = Manager(Model=IntertwineModel, config=DevConfig)
    db.create_all()
    session = db.session
    extend_declarative_base(IntertwineModel, session=session)

    # The steps below are now optional
    Trackable.register_existing(session)  # This loads the whole db and can take 30s or longer
    Trackable.clear_updates()

# Obtaining Instances

There are several ways to obtain instances. All require the model class. For the examples below, import Problem:

    from intertwine.problems.models import Problem

1. Typical SQLAlchemy approach to obtain instance from database:

        session.query(Problem).filter_by(human_id='homelessness').first()

1. Typical Alchy (or Flask-SQLAlchemy) approach to obtain instance from database:

        Problem.query.filter_by(human_id='homelessness').first()

1. Intertwine's Trackable metaclass approach to first check the registry and only load an instance from the database on a registry miss:

        Problem['homelessness']

# Instance Representations (\_\_repr__)

The return value for all the above methods looks like #3. This is because all Intertwine models have a default repr() (via the Trackable metaclass) such that an instance's repr resolves to the instance when evaluated:

    from intertwine.communities.models import Community
    from intertwine.geos.models import Geo
    from intertwine.problems.models import Problem

    p1 = Problem['homelessness']
    g1 = Geo['us/tx/austin']
    c1 = Community[(Problem['homelessness'], None, Geo['us/tx/austin'])]

    assert(eval(repr(p1)) == p1)
    assert(eval(repr(g1)) == g1)
    assert(eval(repr(c1)) == c1)

# Inspecting Instances (\_\_str__)

All Intertwine models have a default str() method via the Jsonable mixin that enables inspection by printing the instance. Continuing from the example above, the following commands inspect the respective instances:

    print(p1)
    print(g1)
    print(c1)

The inspection utilizes the fields() method, which nets out all SQLAlchemy properties, relationships, and synonyms, and then adds any Python property and JsonProperty fields. In general, related object references are designated via their reprs. In some cases, however, related objects have been included as nested structures by utilizing a JsonProperty. JsonProperties can also be used to hide fields or customize how properties are displayed.

# JSON Representations (jsonify)

It's no coincidence that the default str() method is provided by the Jsonable mixin, as the same logic is used to provide a default jsonify() method for every model.