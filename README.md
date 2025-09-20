import { useState, useEffect } from 'react';
import {
  Carousel,
  CarouselContent,
  CarouselItem,
  CarouselNext,
  CarouselPrevious,
} from "/components/ui/carousel";
import { Button } from "/components/ui/button";
import { Card, CardContent } from "/components/ui/card";

const KdramaApp = () => {
  const [activeCategory, setActiveCategory] = useState('popular');
  const [isMenuOpen, setIsMenuOpen] = useState(false);

  // Sample drama data
  const dramaCategories = {
    popular: [
      {
        id: 1,
        title: "Crash Landing on You",
        description: "A South Korean heiress accidentally paraglides into North Korea and meets an army officer",
        year: 2019,
        rating: 4.8,
      },
      {
        id: 2,
        title: "Extraordinary Attorney Woo",
        description: "A brilliant autistic lawyer navigates life and law at a top law firm",
        year: 2022,
        rating: 4.7,
      },
      {
        id: 3,
        title: "Squid Game",
        description: "Hundreds of cash-strapped players accept a strange invitation to compete in children's games",
        year: 2021,
        rating: 4.5,
      },
      {
        id: 4,
        title: "Goblin",
        description: "A goblin seeks to end his immortal life and needs a human bride to do so",
        year: 2016,
        rating: 4.8,
      },
      {
        id: 5,
        title: "Vincenzo",
        description: "A Korean-Italian mafia lawyer gives a conglomerate a taste of its own medicine",
        year: 2021,
        rating: 4.6,
      }
    ],
    upcoming: [
      {
        id: 6,
        title: "The Midnight Romance",
        description: "A romance blossoms between a webtoon artist and a doctor who's afraid of the night",
        year: 2024,
        rating: null,
      },
      {
        id: 7,
        title: "Red Swan",
        description: "A former golf player becomes involved in a dangerous game of secrets and power",
        year: 2024,
        rating: null,
      },
      {
        id: 8,
        title: "The Whirlwind",
        description: "A Prime Minister and a Deputy Prime Minister clash in a political power struggle",
        year: 2024,
        rating: null,
      },
      {
        id: 9,
        title: "Hong Rang",
        description: "A historical drama about a woman who becomes a wanted criminal to survive",
        year: 2024,
        rating: null,
      },
      {
        id: 10,
        title: "The Tyrant",
        description: "A gripping story of four people involved in stealing confidential technology",
        year: 2024,
        rating: null,
      }
    ],
    classic: [
      {
        id: 11,
        title: "Winter Sonata",
        description: "A love story that unfolds when two people meet again after a tragic accident",
        year: 2002,
        rating: 4.5,
      },
      {
        id: 12,
        title: "Jewel in the Palace",
        description: "The story of Jang-geum, the first female royal physician of the Joseon Dynasty",
        year: 2003,
        rating: 4.6,
      },
      {
        id: 13,
        title: "Boys Over Flowers",
        description: "A working-class girl gets a scholarship to an elite school and meets the popular F4 boys",
        year: 2009,
        rating: 4.3,
      },
      {
        id: 14,
        title: "My Love from the Star",
        description: "An alien who landed on Earth 400 years ago falls in love with a top actress",
        year: 2013,
        rating: 4.7,
      },
      {
        id: 15,
        title: "Secret Garden",
        description: "A wealthy CEO and a stuntwoman magically swap bodies and fall in love",
        year: 2010,
        rating: 4.6,
      }
    ]
  };

  // Effect to load new content periodically
  useEffect(() => {
    // In a real app, this would fetch from an API
    const interval = setInterval(() => {
      console.log("Checking for new content updates...");
    }, 300000); // Check every 5 minutes

    return () => clearInterval(interval);
  }, []);

  return (
    <div className="min-h-screen bg-background text-foreground">
      {/* Header */}
      <header className="sticky top-0 z-50 w-full border-b bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60">
        <div className="container flex h-14 items-center justify-between">
          <div className="flex items-center space-x-4">
            <h1 className="text-xl font-bold text-primary">K-DramaFlix</h1>
            <nav className="hidden md:flex space-x-6">
              <button 
                className={`text-sm font-medium ${activeCategory === 'popular' ? 'text-primary' : 'text-muted-foreground hover:text-primary'}`}
                onClick={() => setActiveCategory('popular')}
              >
                Popular
              </button>
              <button 
                className={`text-sm font-medium ${activeCategory === 'upcoming' ? 'text-primary' : 'text-muted-foreground hover:text-primary'}`}
                onClick={() => setActiveCategory('upcoming')}
              >
                Coming Soon
              </button>
              <button 
                className={`text-sm font-medium ${activeCategory === 'classic' ? 'text-primary' : 'text-muted-foreground hover:text-primary'}`}
                onClick={() => setActiveCategory('classic')}
              >
                Classics
              </button>
            </nav>
          </div>
          <div className="flex items-center space-x-4">
            <Button variant="ghost" size="icon">
              <img 
                src="https://placeholder-image-service.onrender.com/image/24x24?prompt=Search icon magnifying glass&id=1a2b3c4d-5e6f-7g8h-9i0j-k1l2m3n4o5p6" 
                alt="Search icon" 
                className="h-5 w-5"
              />
            </Button>
            <Button variant="ghost" size="icon">
              <img 
                src="https://placeholder-image-service.onrender.com/image/24x24?prompt=User profile icon silhouette&id=2b3c4d5e-6f7g-8h9i-0j1k-l2m3n4o5p6q7" 
                alt="User profile" 
                className="h-5 w-5"
              />
            </Button>
            <Button 
              variant="ghost" 
              size="icon" 
              className="md:hidden"
              onClick={() => setIsMenuOpen(!isMenuOpen)}
            >
              <img 
                src="https://placeholder-image-service.onrender.com/image/24x24?prompt=Hamburger menu icon&id=3c4d5e6f-7g8h-9i0j-1k2l-m3n4o5p6q7r8" 
                alt="Menu" 
                className="h-5 w-5"
              />
            </Button>
          </div>
        </div>
      </header>

      {/* Mobile Menu */}
      {isMenuOpen && (
        <div className="md:hidden bg-muted p-4 border-b">
          <div className="flex flex-col space-y-3">
            <button 
              className={`text-sm font-medium py-2 ${activeCategory === 'popular' ? 'text-primary' : 'text-foreground'}`}
              onClick={() => {
                setActiveCategory('popular');
                setIsMenuOpen(false);
              }}
            >
              Popular
            </button>
            <button 
              className={`text-sm font-medium py-2 ${activeCategory === 'upcoming' ? 'text-primary' : 'text-foreground'}`}
              onClick={() => {
                setActiveCategory('upcoming');
                setIsMenuOpen(false);
              }}
            >
              Coming Soon
            </button>
            <button 
              className={`text-sm font-medium py-2 ${activeCategory === 'classic' ? 'text-primary' : 'text-foreground'}`}
              onClick={() => {
                setActiveCategory('classic');
                setIsMenuOpen(false);
              }}
            >
              Classics
            </button>
          </div>
        </div>
      )}

      <main className="container py-8">
        {/* Hero Banner */}
        <div className="relative rounded-lg overflow-hidden mb-12">
          <img 
            src="https://placeholder-image-service.onrender.com/image/1200x500?prompt=Korean drama romantic scene with two leads in beautiful traditional setting&id=4d5e6f7g-8h9i-0j1k-2l3m-n4o5p6q7r8s9" 
            alt="Featured K-drama romantic scene with beautiful scenery" 
            className="w-full h-auto object-cover"
          />
          <div className="absolute bottom-0 left-0 right-0 p-6 bg-gradient-to-t from-background to-transparent">
            <h2 className="text-3xl font-bold mb-2">Crash Landing on You</h2>
            <p className="text-muted-foreground mb-4 max-w-lg">
              A paragliding mishap drops a South Korean heiress in North Korea - and into the life of an army officer, who decides he will help her hide.
            </p>
            <div className="flex space-x-3">
              <Button className="bg-primary hover:bg-primary/90">Play</Button>
              <Button variant="secondary">More Info</Button>
            </div>
          </div>
        </div>

        {/* Category title */}
        <div className="flex items-center justify-between mb-6">
          <h2 className="text-2xl font-bold capitalize">
            {activeCategory === 'popular' && 'Popular Now'}
            {activeCategory === 'upcoming' && 'Coming Soon'}
            {activeCategory === 'classic' && 'Classic Dramas'}
          </h2>
          <Button variant="ghost" className="text-primary">
            View All
          </Button>
        </div>

        {/* Drama Carousel */}
        <Carousel className="w-full">
          <CarouselContent className="-ml-2 md:-ml-4">
            {dramaCategories[activeCategory].map((drama) => (
              <CarouselItem key={drama.id} className="pl-2 md:pl-4 basis-1/2 md:basis-1/3 lg:basis-1/4">
                <div className="p-1">
                  <Card className="overflow-hidden border-0 bg-muted/50 hover:bg-muted transition-colors">
                    <div className="relative">
                      <img
                        src={`https://placeholder-image-service.onrender.com/image/300x450?prompt=Korean drama poster for ${drama.title}&id=${drama.id}a1b2c3d4-5e6f-7g8h-9i0j-k1l2m3n4o5p`}
                        alt={`Poster for ${drama.title}`}
                        className="w-full aspect-[2/3] object-cover"
                      />
                      {drama.rating && (
                        <div className="absolute top-2 right-2 bg-background/80 rounded-full w-10 h-10 flex items-center justify-center">
                          <span className="text-sm font-bold text-primary">{drama.rating}/5</span>
                        </div>
                      )}
                    </div>
                    <CardContent className="p-3">
                      <h3 className="font-semibold text-sm mb-1 line-clamp-1">{drama.title}</h3>
                      <p className="text-xs text-muted-foreground mb-2">{drama.year}</p>
                      <p className="text-xs text-muted-foreground line-clamp-2">{drama.description}</p>
                    </CardContent>
                  </Card>
                </div>
              </CarouselItem>
            ))}
          </CarouselContent>
          <CarouselPrevious className="left-2" />
          <CarouselNext className="right-2" />
        </Carousel>

        {/* Additional Categories */}
        <div className="mt-12">
          <h2 className="text-2xl font-bold mb-6">More to Explore</h2>
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div className="relative rounded-lg overflow-hidden group">
              <img 
                src="https://placeholder-image-service.onrender.com/image/400x200?prompt=Romantic Korean drama scene with couple&id=5e6f7g8h-9i0j-1k2l-3m4n-o5p6q7r8s9t0" 
                alt="Romantic K-drama genre collection" 
                className="w-full h-48 object-cover group-hover:scale-105 transition-transform"
              />
              <div className="absolute inset-0 bg-gradient-to-t from-background to-transparent opacity-90"></div>
              <div className="absolute bottom-4 left-4">
                <h3 className="text-lg font-bold">Romance</h3>
                <p className="text-sm text-muted-foreground">Heart-fluttering love stories</p>
              </div>
            </div>
            
            <div className="relative rounded-lg overflow-hidden group">
              <img 
                src="https://placeholder-image-service.onrender.com/image/400x200?prompt=Thriller Korean drama mysterious scene&id=6f7g8h9i-0j1k-2l3m-4n5o-p6q7r8s9t0u1" 
                alt="Thriller K-drama genre collection" 
                className="w-full h-48 object-cover group-hover:scale-105 transition-transform"
              />
              <div className="absolute inset-0 bg-gradient-to-t from-background to-transparent opacity-90"></div>
              <div className="absolute bottom-4 left-4">
                <h3 className="text-lg font-bold">Thriller</h3>
                <p className="text-sm text-muted-foreground">Edge-of-your-seat suspense</p>
              </div>
            </div>
            
            <div className="relative rounded-lg overflow-hidden group">
              <img 
                src="https://placeholder-image-service.onrender.com/image/400x200?prompt=Historical Korean drama palace scene&id=7g8h9i0j-1k2l-3m4n-5o6p-q7r8s9t0u1v2" 
                alt="Historical K-drama genre collection" 
                className="w-full h-48 object-cover group-hover:scale-105 transition-transform"
              />
              <div className="absolute inset-0 bg-gradient-to-t from-background to-transparent opacity-90"></div>
              <div className="absolute bottom-4 left-4">
                <h3 className="text-lg font-bold">Historical</h3>
                <p className="text-sm text-muted-foreground">Journey to the past</p>
              </div>
            </div>
          </div>
        </div>
      </main>

      {/* Footer */}
      <footer className="border-t bg-muted/50 py-8 mt-12">
        <div className="container">
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div>
              <h3 className="font-semibold mb-4">Company</h3>
              <ul className="space-y-2 text-sm text-muted-foreground">
                <li>About Us</li>
                <li>Jobs</li>
                <li>Contact</li>
              </ul>
            </div>
            <div>
              <h3 className="font-semibold mb-4">Support</h3>
              <ul className="space-y-2 text-sm text-muted-foreground">
                <li>Help Center</li>
                <li>FAQ</li>
                <li>Devices</li>
              </ul>
            </div>
            <div>
              <h3 className="font-semibold mb-4">Legal</h3>
              <ul className="space-y-2 text-sm text-muted-foreground">
                <li>Terms of Use</li>
                <li>Privacy Policy</li>
                <li>Cookie Preferences</li>
              </ul>
            </div>
            <div>
              <h3 className="font-semibold mb-4">Follow Us</h3>
              <div className="flex space-x-4">
                <img 
                  src="https://placeholder-image-service.onrender.com/image/24x24?prompt=Facebook social media icon&id=8h9i0j1k-2l3m-4n5o-6p7q-r8s9t0u1v2w3" 
                  alt="Facebook" 
                  className="h-6 w-6"
                />
                <img 
                  src="https://placeholder-image-service.onrender.com/image/24x24?prompt=Twitter social media icon&id=9i0j1k2l-3m4n-5o6p-7q8r-s9t0u1v2w3x4" 
                  alt="Twitter" 
                  className="h-6 w-6"
                />
                <img 
                  src="https://placeholder-image-service.onrender.com/image/24x24?prompt=Instagram social media icon&id=0j1k2l3m-4n5o-6p7q-8r9s-t0u1v2w3x4y5" 
                  alt="Instagram" 
                  className="h-6 w-6"
                />
              </div>
            </div>
          </div>
          <div className="mt-8 pt-8 border-t text-center text-sm text-muted-foreground">
            <p>© 2024 K-DramaFlix. All rights reserved.</p>
          </div>
        </div>
      </footer>
    </div>
  );
};

export default KdramaApp;# Kdrama-app
kdrama 
